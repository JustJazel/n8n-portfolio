# 📦 Order Status Checker — Workflow Portfolio Project

## Overview

An AI-powered voice agent that allows customers to call in, provide their order number, and instantly receive their order status — all without any human involvement.

Built with **VAPI** (voice AI) + **n8n** (automation) + **Google Sheets** (data source).

---

## How It Works

```
Customer Calls → VAPI Answers → Captures Order Number → n8n Looks Up Order → VAPI Reads Back Status
```

---

## Workflow Breakdown

### Step 1 — Inbound Call (VAPI)
- Customer calls a dedicated phone number powered by VAPI
- VAPI greets the caller with a custom message:
  > *"Hi! Welcome to [Company Name]. Please say or enter your order number to check your status."*
- VAPI captures the order number via speech recognition

---

### Step 2 — Webhook Trigger (VAPI → n8n)
- VAPI sends the captured order number to an **n8n Webhook** via HTTP POST
- Payload example:
```json
{
  "order_number": "ORD-10245",
  "caller_number": "+61412345678"
}
```

---

### Step 3 — Order Lookup (n8n)
- n8n receives the webhook and searches a **Google Sheet** for the matching order number
- Google Sheet columns:
  | Order Number | Customer Name | Product | Status | Estimated Delivery |
  |---|---|---|---|---|
  | ORD-10245 | John Smith | Timber Pack A | Shipped | 2 Aug 2026 |

- If order is **found** → pass details back to VAPI
- If order is **not found** → return a "not found" message

---

### Step 4 — Response Back to VAPI (n8n → VAPI)
- n8n sends the order details back to VAPI via API
- VAPI reads the status back to the caller:
  > *"Your order ORD-10245 is currently Shipped and is estimated to arrive on 2 August 2026. Is there anything else I can help you with?"*

---

### Step 5 — Fallback Handling
- If order not found:
  > *"Sorry, I wasn't able to find an order with that number. Please double check and try again, or press 0 to speak with a team member."*
- If n8n times out or errors:
  > *"We're experiencing a technical issue. Please try again shortly or contact us directly."*

---

## Tech Stack

| Tool | Role |
|---|---|
| **VAPI** | Handles inbound calls, speech-to-text, text-to-speech |
| **n8n** | Automation engine — receives webhook, queries data, returns response |
| **Google Sheets** | Order database / data source |
| **OpenRouter / GPT** | (Optional) AI layer for more natural responses |
| **Twilio / VAPI Phone** | Phone number for inbound calls |

---

## Nodes in n8n

1. **Webhook** — receives order number from VAPI
2. **Google Sheets (Read)** — looks up the order number
3. **IF Node** — checks if order was found or not
4. **HTTP Request** — sends response back to VAPI
5. **Error Handler** — catches failures and returns fallback message

---

## Example Google Sheet Structure

| Order Number | Customer Name | Product | Status | Estimated Delivery | Notes |
|---|---|---|---|---|---|
| ORD-10245 | John Smith | Timber Pack A | Shipped | 2 Aug 2026 | |
| ORD-10246 | Jane Doe | Flooring Kit B | Processing | 5 Aug 2026 | |
| ORD-10247 | Bob Lee | Decking Set C | Delivered | 28 Jul 2026 | Left at front door |

---

## Possible Enhancements

- 🔔 **SMS confirmation** — send order details via SMS after the call
- 📧 **Email follow-up** — email a full order summary to the customer
- 🤖 **AI-powered responses** — use OpenRouter to generate more natural, conversational replies
- 📊 **Analytics** — log every call to a Google Sheet for reporting
- 🔗 **CRM integration** — pull order data from HubSpot or Airtable instead of Google Sheets
- 🌐 **Multi-language support** — VAPI supports multiple languages for international customers

---

## Why This Is Impressive for a Portfolio

- Combines **voice AI + workflow automation** — a rare and in-demand skill set
- Solves a **real business problem** — order enquiries are one of the most common customer support calls
- Fully **end-to-end** — from phone call to data lookup to voice response
- **Scalable** — works for 1 order or 10,000 orders
- Easy to **adapt to any industry** — retail, logistics, property, legal, medical

---

## Project Status

- [ ] VAPI account set up
- [ ] Phone number configured
- [ ] n8n webhook created
- [ ] Google Sheet data source connected
- [ ] Order lookup logic built
- [ ] VAPI response configured
- [ ] Fallback handling added
- [ ] End-to-end testing completed
- [ ] Portfolio documentation written

---

*Built by Jazel Equia | Awesomate Automation Engineer*
