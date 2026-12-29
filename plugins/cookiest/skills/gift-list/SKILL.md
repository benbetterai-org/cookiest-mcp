---
name: gift-list
description: Use when the user wants to send Crumbl cookie boxes to multiple recipients at once, such as a list of clients, sales prospects, team members, or event attendees.
---

# Multi-Recipient Gift List with Cookiest

Use this workflow when the user provides two or more recipients to receive Cookiest boxes. Each recipient address is a separate Cookiest order, and every order must be quoted and explicitly approved before any hold is placed.

## 1. Validate and gather fields per recipient

For each recipient in the list, ensure you have:

- Recipient name and 10-digit US phone number
- Complete US street address (`line1`, optional `line2`, `city`, `state`, `zip`)
- Pack size (`4`, `6`, or `12`) and quantity
- Delivery date (`YYYY-MM-DD`, Monday through Saturday, up to 21 days ahead)
- Optional personalized `box_note` (up to 150 characters per recipient)

If any recipient is missing required details or has a PO box, list the missing items and ask the user before proceeding.

## 2. Quote every recipient first

- Call `get_quote` for each recipient address and box selection (read-only, no card hold).
- Note any recipients that return `deliverable: false`, `lookup_unavailable`, or an address validation issue. Separate deliverable recipients from undeliverable ones.

## 3. Show one combined approval summary

Present a clear table before placing any orders:

- Recipient name and city/state
- Pack size and delivery date
- Personalized box note (if any)
- Per-recipient estimated total and `max_total_cents` hold ceiling
- Combined total of all `max_total_cents` hold ceilings across all deliverable recipients
- Any skipped recipients and why they could not be quoted

Ask for one explicit confirmation from the user to place all listed deliverable orders. Never place orders silently, and never treat approval for one recipient as approval for additional recipients.

## 4. Place orders one at a time with unique keys

Only after the user confirms:

- Call `send_cookies` sequentially (one recipient at a time) for each approved recipient.
- Use a distinct `idempotency_key` for every recipient (for example `giftlist-<batch-id>-<index>`), reusing that recipient's key only if retrying that same recipient.
- Pass each recipient's quoted `approved_max_total_cents` so no single order can exceed its approved hold ceiling.
- If a payment error (`no_card`, `card_declined`) or `insufficient_scope` occurs, stop immediately instead of retrying the remaining recipients, and report the error with recovery steps.

## 5. Report results

Summarize the completed batch with two clear lists:

- **Submitted orders**: recipient name, order ID, delivery date, status (`processing`), and hold ceiling.
- **Not submitted / failed**: recipient name, exact error reason, and next step to fix.
