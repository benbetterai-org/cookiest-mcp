---
name: send-cookies
description: Use when the user wants to send a local US Crumbl cookie box to a client, prospect, candidate, colleague, friend, or family member, check cookie delivery coverage or weekly flavors, quote a cookie delivery, or check the status of an existing Cookiest order.
---

# Send Cookies with Cookiest

Follow this order of steps whenever the user asks to send a cookie box to one recipient. Never skip confirmation before calling `send_cookies`, because `send_cookies` places a hold on a real payment card.

## 1. Check coverage when the address is uncertain

- If the user only provides a city, ZIP code, or partial address, call `check_coverage` first to confirm whether a local store delivers there.
- Delivery is US local delivery only, Monday through Saturday (Sundays are closed; no PO boxes).

## 2. Show weekly flavors if the user wants to choose

- If the user asks what flavors are available or wants to pick specific cookies, call `get_weekly_menu` for that ZIP, address, or `store_slug`.
- If the user does not ask for specific flavors, omit `items[].flavors` so Cookiest uses the curated weekly mix.
- When flavors are specified on an item, verify that flavor quantities sum exactly to the pack size (`4`, `6`, or `12`).

## 3. Quote before collecting everything or placing

- Once you have a full US street address (`line1`, optional `line2`, `city`, `state`, `zip`) and pack selection (`4`, `6`, or `12`, quantity `1` to `10`), call `get_quote`.
- Share whether `deliverable` is `true`, the serving store, the estimated total, and `max_total_cents` (the maximum card hold ceiling).
- If `deliverable` is `false`, do not try to place an order; ask for a different street address.
- If `deliverable` is `null` (`lookup_unavailable`), wait 30 to 60 seconds before retrying rather than looping.
- If `address_validation` flags a missing apartment/suite number (`missing_unit_number`) or unconfirmed street, ask the user to fix the address and re-quote.

## 4. Collect recipient details and call `review_order`

Before calling `review_order`, collect:

- Recipient full name (2 to 80 characters)
- Recipient 10-digit US phone number (for courier delivery handoff)
- Delivery date (`YYYY-MM-DD`, Monday through Saturday, up to 21 days ahead in `America/Los_Angeles`; omit for the next open day)
- Optional printed box note (up to 150 characters)
- Optional driver delivery instructions (up to 200 characters)

Call `review_order` (read-only, places no hold) so the user sees the complete summary, printed box-note preview, and hold ceiling.

## 5. Place only after explicit confirmation

- Wait for the user to confirm the reviewed order (either by clicking **Place order** on the review card or confirming in chat).
- When calling `send_cookies`:
  - Generate one unique `idempotency_key` for this order and reuse that exact key if a retry is needed.
  - Pass `approved_max_total_cents` equal to the `max_total_cents` returned by `review_order` so the server rejects the order if store pricing increased.
- If `send_cookies` returns `402 no_card` or `card_declined`, call `get_card_update_link` and direct the user to update their card on `https://cookiestapi.com/account` before retrying with the same `idempotency_key`.
- If `send_cookies` returns `403 insufficient_scope`, ask the user to reconnect Cookiest with `orders:write` enabled.

## 6. Report status clearly

- New orders start in `processing` while a Cookiest operator reviews and approves the order before store placement.
- Report the order ID, status (`processing`), delivery date, and hold ceiling, and offer to check `get_order_status` later.
- If an order shows `next_action.type === "request_support"`, offer to call `request_order_support` with the user's message.
