# VAPI Order Status Checker — "Bob"

An AI phone assistant that answers order status calls, reads the status back naturally, and automatically sends a matching follow-up email — backed by a Google Sheet acting as the order database.


---
## DEMO Link
https://drive.google.com/file/d/1rjMwiAJKSS7qxe0xlgc64dJ2BPg5b2rH/view?usp=sharing

## How it works

```
Caller ──▶ Bob (VAPI Assistant) ──▶ Webhook (n8n) ──▶ Look up order
                                                          │
                                          ┌───────────────┴───────────────┐
                                          ▼                               ▼
                                 Verbal reply to caller          Status-specific email
```

A caller asks about their order and gives an order number, in whatever form they say it (with or without "ORD," with or without a dash, spelled out, said as bare digits). The assistant calls `check_order_status`, which hits the n8n webhook. The workflow looks up the order, replies with the status read back naturally, and — in parallel — sends the caller a follow-up email matching that status, so they have a written record with the order number for tracking.

---

## The tool

### `check_order_status`

**Parameter:** `orderNumber` (required)

**Matching logic, in order of attempts:**
1. **Normalize** — strip spaces, dashes, and casing differences from what the caller said (e.g. "ORD 1004" and "ord-1004" both become the same internal value)
2. **Bare-number safety net** — if the caller only gave digits with no "ORD" at all (e.g. just "1001"), the workflow automatically tries prefixing "ORD" itself before searching, rather than failing outright
3. **Exact match** against the normalized Order Number column
4. **Fuzzy fallback** — if nothing matches exactly, tries an edit-distance comparison (tolerating roughly 1–2 character differences) to catch minor mishearings
5. If nothing matches even with fuzzy tolerance, replies asking the caller to double-check the number, rather than guessing or failing silently

This matching logic is deliberately layered so that the system prompt telling Bob to normalize order numbers is a *nice-to-have*, not a requirement — the workflow handles the bare-number case on its own regardless of what the assistant actually sends.

---

## Status-based email notifications

Every successful lookup also fires a matching email in the background, sent to whatever address is in that order's **Email** column. The order number is always in the subject line for tracking.

| Status | Email content |
|---|---|
| **Shipped** | Confirms it's shipped, gives the estimated delivery date |
| **Processing** | Shares the order notes plus estimated delivery |
| **Delivered** | Simple thank-you message |
| **Out for Delivery** | Estimated delivery date plus notes |
| **Delayed** | Apologizes, shares the notes explaining the delay |
| **Cancelled** | Reassures the customer, invites them to reorder anytime |

Any status outside this list is read back to the caller verbally as usual, but doesn't trigger an email — there's no template for it, so the workflow skips silently rather than sending something half-formed.

---

## Google Sheet structure

**Orders tab** (internally named "Untitled" — a quirk of how it was created via CSV import; the workflow references it by its internal tab ID, not by name, so this doesn't cause problems):

| Column | Notes |
|---|---|
| Order Number | Unique per row; matched on with normalization + fuzzy tolerance + bare-number prefixing |
| Customer Name | Reference only, not currently read aloud |
| Status | Free text — read back verbatim, so keep phrasing natural for speech |
| Order Date | Reference only |
| Estimated Delivery | Read back to the caller and included in emails, when present |
| Notes | Read back to the caller and included in emails, when present |
| Email | Where the status notification email is sent — currently set to a test address (`equiajazel@gmail.com`) for all sample rows |

---

## Setting up the VAPI side (already done, for reference)

**Assistant:** "Bob Order Status Checker" — opens with "Hello, I am Bob," system prompt instructs it to ask for the order number, call the tool, and read back the result naturally, plus normalize spoken order numbers into ORD-XXXX format.

**Tool:** `check_order_status`, Custom Tool type, parameters JSON:
```json
{
  "type": "object",
  "properties": {
    "orderNumber": {
      "type": "string",
      "description": "The customer's order number, e.g. 'ORD-1004'. Ask the caller to repeat it if unclear."
    }
  },
  "required": ["orderNumber"]
}
```
Server URL: `https://lilylia.awesomate.io/webhook/vapi-order-status`

---

## Known limitations

- **No caller identity verification** — anyone who has (or guesses) a valid order number can hear its status and trigger an email about it. If this goes customer-facing at scale, add a second verification factor (e.g. matching the caller's name against the row) before revealing details.
- **No simultaneous multi-order lookup** — the tool accepts one order number per call. If a caller asks about two orders in the same conversation, Bob has to call the tool twice, one after another, rather than getting both answers from a single request. This mirrors how a human support agent works too: pull up one file, answer, then pull up the next — the conversation feels continuous, but the lookup itself is always one-at-a-time. This could be changed later by redesigning the tool to accept a list of order numbers and having the workflow loop through them in one execution, but isn't built that way currently.
- **Fuzzy matching has limits** — tolerates small edit distances, not wildly different transcription errors.
- **Email column is currently test data** — every sample row points to the same test address. Before this goes live with real customers, the Email column needs to be populated with actual customer emails per order.
- **No escalation path** — if a caller has a problem the bot can't solve (damaged item, wrong address, refund request), there's currently no way to hand off to a human or log the issue anywhere. Worth adding if this moves beyond a demo.
