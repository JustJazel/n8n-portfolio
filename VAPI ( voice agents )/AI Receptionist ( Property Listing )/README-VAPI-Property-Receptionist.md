# VAPI AI Receptionist — Property Management

An AI phone receptionist that answers calls about property viewings, checks live availability, books viewings, and handles cancellations — fully automated, end to end.

---
## Links
Demo: https://drive.google.com/file/d/1eTWuNl5K-x4N5SHKWR6zPhLSaI1tWMs6/view?usp=sharing

Sheet: https://docs.google.com/spreadsheets/d/1Va6mSTHIbX1F_LSZo7dttrc0KTYZCZP8/edit?usp=sharing&ouid=117691437640271402695&rtpof=true&sd=true
## How it works

A caller talks to the VAPI assistant. Based on what they say, the assistant calls one of three tools, each of which hits the same n8n webhook. The webhook routes to the right logic based on which tool was called, does the actual work (reading/writing the sheet, creating/deleting calendar events, sending email), and replies with what the assistant should say back to the caller.

```
Caller ──▶ VAPI Assistant ──▶ Webhook (n8n) ──▶ Switch on tool name
                                                    ├─ check_availability
                                                    ├─ book_viewing
                                                    └─ cancel_booking
```

---

## The three tools

### 1. `check_availability`
Looks up available properties, optionally filtered by suburb and/or bedroom count.

**Parameters:** `suburb` (optional), `bedrooms` (optional)

**What it does:**
- Reads every row in the **Listings** tab
- Filters to `Status = Available`, matching suburb (fuzzy-matched, see below) and bedroom count if given
- Returns up to 3 matches to the caller

**Fuzzy suburb matching:** Suburb names are matched with a small tolerance for misspellings or mishearings (e.g. a caller saying "Surrey Hills" still matches "Surry Hills" in the sheet). This uses edit-distance comparison, not just exact/substring matching, so minor STT transcription errors don't cause real listings to be missed.

### 2. `book_viewing`
Books a viewing once the caller has chosen a property and a time.

**Parameters (all required except phone):** `propertyId`, `address`, `callerName`, `callerEmail`, `viewingDateTime`, `callerPhone` (optional)

**What it does, in order:**
1. Marks the listing `Booked` in the **Listings** tab
2. Creates a Google Calendar event (see Timezone Handling below)
3. Logs the booking to the **Bookings** tab, including the Calendar Event ID (needed later for cancellations)
4. Sends a confirmation email to the caller
5. Confirms the booking back to the caller verbally

### 3. `cancel_booking`
Cancels an existing booking and frees up the listing.

**Parameters:** `propertyId` (required)

**What it does:**
1. Looks up the most recent booking for that Property ID in the **Bookings** tab
2. If found: flips the listing back to `Available`, deletes the Google Calendar event, confirms cancellation to the caller
3. If not found: tells the caller it couldn't locate an active booking for that property, rather than failing silently

**Note:** cancellation removes the calendar event but keeps the row in the Bookings log — it's a running history, not a live status table. The Listings tab is always the source of truth for current availability.

---

## Timezone handling

This is the part that trips up most voice-AI booking systems, so it's worth explaining in detail.

**The problem:** A caller might be in a completely different timezone from the property (or from wherever the assistant's server infrastructure runs). If the assistant just said "book me for 2pm Tuesday," which 2pm — the caller's, the property's, or the server's?

**How this system solves it:**

1. **The assistant always converts spoken time into an explicit ISO 8601 timestamp with a UTC offset**, not a bare time. The `book_viewing` tool's parameter description explicitly instructs the model to do this conversion — e.g. "2pm next Tuesday" becomes `2026-08-05T14:00:00+10:00`, not just `14:00`. The `+10:00` is the critical part: it pins down the exact moment in time, unambiguously, regardless of where anyone involved is physically located.

2. **The n8n workflow never re-interprets that offset.** The Google Calendar node passes the ISO string straight through to Google's API. Since the string already contains an explicit offset, there's no ambiguity for Google to resolve — the event lands at the exact instant the caller meant, not shifted by a server's local timezone or n8n's configured timezone.

3. **Google Calendar then displays it correctly for whoever views it**, converting that fixed instant into the calendar's own configured timezone (currently `Australia/Sydney`). So if a caller in, say, US Pacific Time books a viewing, the ISO timestamp captures the exact moment they meant, and it shows up on your Sydney calendar already converted to the correct local time — no manual math required by anyone.

4. **The event's end time is calculated as start + 1 hour** using the same fixed instant, so the duration is timezone-agnostic by construction — it's always exactly 60 minutes after the start, wherever "start" ends up displaying.

**In short:** the system treats time-with-timezone as a single, precise point on a shared timeline, not as a plain clock time that has to be guessed at. As long as the assistant correctly captures the caller's intended offset when converting spoken language into the ISO timestamp, everything downstream — the calendar event, the confirmation email, the booking log — stays accurate regardless of who's calling from where.

**One thing worth testing further:** the reliability of that spoken-language-to-ISO-with-offset conversion depends on the LLM correctly inferring the caller's timezone from context (or asking, if it's unclear). If a caller doesn't mention their location and it's ambiguous, it's worth having the assistant ask a clarifying question rather than guessing — you may want to reinforce this in the system prompt if you notice timezone mistakes during real calls.

---

## Google Sheet structure

**Listings tab:**

| Column | Notes |
|---|---|
| Property ID | Unique per row; matched on for booking/cancelling |
| Address | |
| Suburb | Matched with fuzzy tolerance |
| Bedrooms | |
| Bathrooms | Not read by the workflow, informational only |
| Rent | |
| Status | Must be exactly `Available`, `Booked`, or `Off Market` |

**Bookings tab:**

| Column | Notes |
|---|---|
| Booking ID | The VAPI tool call ID |
| Property ID | |
| Address | |
| Caller Name | |
| Caller Email | |
| Caller Phone | |
| Viewing Time | ISO 8601, with offset |
| Booked At | Timestamp of when the booking was logged |
| Calendar Event ID | Used by `cancel_booking` to find and delete the right event |

---

## Status field behavior

| Status | Set automatically? |
|---|---|
| `Available → Booked` | Yes — via `book_viewing` |
| `Booked → Available` | Yes — via `cancel_booking` (only if the booking exists in the Bookings log) |
| `Off Market` | No — manual only, by design. This reflects a landlord/agency decision, not something a caller should ever be able to trigger. |

---

## Known limitations

- **Bookings made before a listing's status was correctly logged** (i.e. from early testing, before this system was fully debugged) won't be findable by `cancel_booking`, since it relies on the Bookings log rather than the calendar itself. Any such stragglers need a manual fix in the sheet.
- **No double-booking protection on time slots** — the system checks a property's `Status`, not whether a specific time slot is already taken. Two callers can't book the *same* property twice (the second would see it as unavailable once booked), but there's no check for overlapping viewing times if a listing's status is manually reset.
- **Suburb fuzzy-matching has limits** — it tolerates small edit distances (roughly 1–2 character differences), not wildly different phonetic misunderstandings.