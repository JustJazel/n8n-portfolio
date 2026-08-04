# Why Bob Can't Search Multiple Orders at Once

## The short answer

The `check_order_status` tool is built to accept **one order number per call**, and the workflow that looks it up processes that single request **start to finish before it can take the next one**. There's no built-in way, right now, for a caller to say "check ORD-1001 and ORD-1002" and get both answers back from a single request.

This isn't a bug — it's just how the system was designed, for reasons that are worth understanding.

---

## The technical reason

**1. The tool's schema only accepts one value**

```json
{
  "orderNumber": {
    "type": "string",
    "description": "The customer's order number..."
  }
}
```

`orderNumber` is defined as a single string, not a list. When VAPI's model decides to call `check_order_status`, it can only hand over one order number in that field — there's no second slot for a follow-up number. If a caller asks about two orders, the assistant would need to call the tool **twice**, one after another, not once with two values.

**2. The lookup itself runs step by step, not in parallel**

Inside the n8n workflow, the process for a single request is:

```
Receive request → Read the whole sheet → Search for the match →
Build the reply → Send the response
```

Each of those steps waits for the one before it to finish. There's nothing wrong with that — it's a perfectly normal way to build a lookup — but it does mean that a single execution of the workflow is entirely occupied with one order number until it's done. A second question has to wait for a new, separate execution to start.

**3. Webhook-based tools are built for one request, one response**

VAPI calls the webhook, waits for a reply, and reads that reply back to the caller. The interaction is fundamentally *one question in, one answer out*. Handling "check these three orders together" would require redesigning both the tool's parameters (to accept a list) and the workflow's logic (to loop through multiple order numbers in one execution and combine the results into one reply) — which is possible, but isn't how this was built.

---

## The real-life analogy

Think about calling a customer service line and reaching a single support agent.

You say: *"Can you check on order 1001 and also order 1002?"*

A real agent doesn't have two pairs of hands. They:
1. Pull up order 1001 in their system
2. Read you the status
3. **Then** pull up order 1002
4. Read you that status

Even though it feels like "one conversation," the agent is still doing two separate lookups, one after the other — not glancing at both screens at once. If you called a support line with ten different order numbers, the agent would go through them one at a time, not all simultaneously. The *conversation* feels continuous, but the *work* is sequential.

That's exactly how Bob works. Each order number is its own "pull up the file, read it back" action. The assistant *can* handle multiple orders in one phone call — it would just need to call the tool once per order, the same way a human agent would look up one file, then the next, then the next. What it can't do is glance at two order files at the exact same instant and answer about both from a single lookup.

---

## Could this be changed?

Yes, if it became a priority. Two ways to approach it:

- **Sequential-but-invisible-to-the-caller:** Keep the one-at-a-time tool as is, but rely on the assistant to just call it multiple times in a row during the same conversation (already technically possible today — the assistant just needs to recognize "check on these two orders" as two separate tool calls, one after another). This wouldn't need any workflow changes.
- **True batch lookup:** Redesign the tool to accept an array of order numbers (`orderNumbers: ["ORD-1001", "ORD-1002"]`), and rebuild the n8n workflow's matching logic to loop through the whole list in one execution, returning a combined reply for all of them at once. This is more work, but would let the assistant answer "here's the status of both your orders" as a single, faster response instead of two back-to-back lookups.

For now, the system handles multiple orders just fine across a conversation — just not within a single tool call.
