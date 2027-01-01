# Cookiest MCP

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/benbetterai-org/cookiest-mcp)

Cookiest is a Crumbl cookie delivery REST API and remote MCP server for B2B gifting. Connect Claude Desktop, Claude Web, Cursor, Hermes, ChatGPT, or any Streamable HTTP MCP client and send warm Crumbl cookie boxes with local delivery from the nearest Crumbl store, same-day or scheduled ahead (Monday through Saturday).

Cookiest is independent and not affiliated with Crumbl.

- Website: https://cookiestapi.com
- MCP endpoint: `https://cookiestapi.com/api/mcp` (Streamable HTTP + MCP Apps `ui://cookiest/app.html`)
- REST base URL: `https://cookiestapi.com/api/v1`
- Auth: **MCP OAuth 2.1** (RFC 9728, RFC 8414, SEP-991 CIMD, RFC 7591 Dynamic Client Registration, PKCE `S256`, RFC 8707 resource binding) or optional `Authorization: Bearer <COOKIEST_API_KEY>`
- Claude Plugin bundle: [`plugins/cookiest/`](./plugins/cookiest/) (`.mcp.json` + `send-cookies` and `gift-list` skills)

## Pricing

During beta, pricing is 100% pass-through. You pay Crumbl's exact total: cookies, Crumbl's distance-based delivery fee (typically $5 to $11), local tax, and a 15% driver tip. The Cookiest fee is $0.00.

A free quote returns every component separately (`lines[].unit_cents`, `delivery_fee_estimate_cents`, `tip_cents`, `service_fee_cents: 0`) plus `max_total_cents`, the most that can be held on the saved card. Choose packs of 4, 6, or 12, pick a same-day or scheduled future delivery date (Monday through Saturday, skipping Sundays), and include an optional box note up to 150 characters.

By default, Cookiest curates a balanced mix of that week's in-stock rotating flavors plus Chocolate Chip so you can send a box in one call. To pick exact cookies, call `get_weekly_menu` (or `GET /api/v1/menu`) to inspect that store's live flavor lineup with cookie photos and descriptions, then pass optional `flavors: [{ name, quantity }]` per pack on `get_quote` and `send_cookies`.

Typical all-in estimates before local tax:

| Pack | Typical estimate before local tax |
| --- | --- |
| 4-pack | about $29 to $39 |
| 6-pack | about $37 to $49 |
| 12-pack | about $60 to $82 |

## Features

- **Coverage checker:** Call `check_coverage`, or the public `GET /api/v1/coverage` endpoint with no API key, to see whether a US ZIP code or street address is in delivery range. It returns the nearest Crumbl store, approximate distance, and estimated delivery fee. Results for a ZIP code alone are marked as likely.
- **Gift claim links:** When you do not have a recipient's address or phone number, use `create_gift_link` to create a shareable claim URL. The recipient enters a deliverable US address within your budget cap (`max_budget_cents`), and no card hold is placed until they claim. Use `get_gift_link` to check a link or `cancel_gift_link` to cancel an unclaimed one. To look up an office first, `find_work_address` finds a deliverable US work address and phone number and suggests a claim link when the match is uncertain.
  - **Recipient email updates:** The claim page has an optional **Email for delivery updates** field, prefilled from `recipient_email` when the sender sets it with `create_gift_link`. If an email is given, the recipient gets a confirmation when the order is placed (items, delivery date, address, and Crumbl reference) and updates when it is delivered, cancelled, or fails. These emails contain no prices or card details. A Cookiest admin can also attach a recipient email to an existing order. Recipients who sign in with that email see their gifts under **Gifts received** on [their account](https://cookiestapi.com/account).
- **[Bulk gifting](https://cookiestapi.com/docs#batch):** Call `quote_batch` to price up to 20 recipients, then `send_cookies_batch` with `confirm: true` after the sender approves. Each recipient becomes a separate order with the same spend caps, wallet, and approval rules as a single order. A recipient that cannot be delivered returns an error for that row without blocking the rest. Track every recipient with `get_batch_status`.
- **Spend caps and prepaid wallet:** On [your account](https://cookiestapi.com/account), add prepaid credit ($100, $250, $500, or $1000). Orders use prepaid credit first and fall back to the saved card if the balance is low. Set per-order, daily (24 hour), monthly, and approval limits for each API key or OAuth app. `get_wallet_balance` returns the available balance and the active limits.

## Quickstart (OAuth 2.1, no API key copy-paste)

No credit card is required to connect and run up to 10 free quotes per 24 hours. Save a card on [https://cookiestapi.com/account](https://cookiestapi.com/account) only when you are ready to send cookies.

### Claude Desktop & Claude Web

1. Open **Settings > Connectors** (or **Organization settings > Connectors** on Team/Enterprise) and click **Add custom connector**.
2. Enter `https://cookiestapi.com/api/mcp`.
3. Click **Connect**, sign in with your Cookiest email link, choose permissions (`quotes:read`, optional `orders:write` and `orders:read`), and click **Approve & connect**.
4. Enable Cookiest in your chat and ask Claude to quote a US street address before sending.

### Cursor

Add the remote server to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global), or use the 1-click **Add to Cursor** link on [https://cookiestapi.com/account](https://cookiestapi.com/account):

```json
{
  "mcpServers": {
    "cookiest": {
      "url": "https://cookiestapi.com/api/mcp"
    }
  }
}
```

Cursor automatically discovers Cookiest's OAuth 2.1 metadata and opens your browser to approve the connection.

### Hermes

```bash
hermes mcp add cookiest --url https://cookiestapi.com/api/mcp --auth oauth
```

Approve in your browser when prompted. Disconnect anytime from [https://cookiestapi.com/account](https://cookiestapi.com/account).

### ChatGPT

On ChatGPT Business, Enterprise, or Edu workspaces with custom MCP connectors enabled, add `https://cookiestapi.com/api/mcp` with OAuth authentication and approve the requested scopes.

### Claude Code

```bash
claude mcp add --transport http cookiest https://cookiestapi.com/api/mcp
```

### Headless scripts & manual Bearer API key fallback

For scripts, CI, or MCP clients without OAuth, create an API key on [https://cookiestapi.com/account](https://cookiestapi.com/account) (keys start with `ck_` and are shown once), store it in `COOKIEST_API_KEY` (never paste keys into chat transcripts or commit them to git), and pass `Authorization: Bearer <COOKIEST_API_KEY>`:

```json
{
  "mcpServers": {
    "cookiest": {
      "type": "http",
      "url": "https://cookiestapi.com/api/mcp",
      "headers": {
        "Authorization": "Bearer ${env:COOKIEST_API_KEY}"
      }
    }
  }
}
```

The same Bearer key works for REST requests to `https://cookiestapi.com/api/v1`. An autonomous agent with its own inbox (`mail.grokbot.com`, `dotmail.com`, or `agentmail.to`) can also self-sign up through REST; see [llms.txt](https://cookiestapi.com/llms.txt).

## OAuth scopes

| Scope | Grants access to |
| --- | --- |
| `quotes:read` | `check_coverage`, `find_work_address`, `get_weekly_menu`, `get_quote`, `review_order`, `quote_batch`, `get_wallet_balance` (required base scope) |
| `orders:write` | `send_cookies`, `send_cookies_batch`, `get_order_status`, `get_batch_status`, `request_order_support`, `get_card_update_link`, `create_gift_link`, `get_gift_link`, `cancel_gift_link`, `get_wallet_balance` |
| `orders:read` | `get_order_status`, `get_batch_status`, `list_orders`, `get_gift_link`, `get_wallet_balance` |

Every OAuth grant can be disconnected independently on [https://cookiestapi.com/account](https://cookiestapi.com/account).

## Tools

| Tool | What it does | Scope | readOnlyHint | destructiveHint |
| --- | --- | --- | --- | --- |
| `check_coverage` | Checks whether a local Crumbl store delivers to a US ZIP or street address, with nearest store name and estimated fee. | `quotes:read` | true | false |
| `get_weekly_menu` | Returns the weekly flavor lineup for one store and renders an interactive flavor carousel in MCP Apps hosts. | `quotes:read` | true | false |
| `get_quote` | Returns deliverability, address validation, itemized price estimates, and hold ceiling, plus an inline quote card. | `quotes:read` | true | false |
| `review_order` | Validates recipient, address, items, delivery date, and box note and renders an inline confirmation card with no card hold. | `quotes:read` | true | false |
| `quote_batch` | Quotes up to 20 recipients and returns per-recipient quotes, errors, and batch totals. Places no hold. | `quotes:read` | true | false |
| `send_cookies` | Places a hold on the saved card for up to `max_total_cents` and creates an order. Supports `idempotency_key` and `approved_max_total_cents`. | `orders:write` | false | true |
| `send_cookies_batch` | Creates up to 20 delivery orders under the same spend caps, wallet, and approval rules as `send_cookies`. Requires `confirm: true` and supports `idempotency_key`. | `orders:write` | false | true |
| `get_order_status` | Returns order status, `status_message`, totals, and `next_action`, plus an inline status card. | `orders:read` or `orders:write` | true | false |
| `get_batch_status` | Returns per-recipient order status for a batch, plus the original errors for recipients that could not be ordered. | `orders:read` or `orders:write` | true | false |
| `list_orders` | Lists this account's orders, newest first. Optional `limit` (1 to 50) and `compact` flag. | `orders:read` | true | false |
| `request_order_support` | Emails support about one order on this account. | `orders:write` | false | false |
| `get_card_update_link` | Mints a card setup URL (`{ url, account_url }`) so the account owner can save or replace their card. | `orders:write` | false | false |
| `create_gift_link` | Creates a shareable gift claim URL for a recipient whose address or phone you do not have. Requires a saved card; places no hold until claimed. | `orders:write` | false | false |
| `get_gift_link` | Returns a gift link's status (`open`, `claimed`, `expired`, or `cancelled`), budget cap, expiry, and order ID once claimed. | `orders:read` or `orders:write` | true | false |
| `cancel_gift_link` | Cancels an open, unclaimed gift link so it can no longer be redeemed. | `orders:write` | false | true |
| `find_work_address` | Finds a deliverable US work address and phone number for a recipient, with a confidence level, and recommends `create_gift_link` when uncertain. | `quotes:read` | true | false |
| `get_wallet_balance` | Returns the available prepaid wallet balance, recent ledger entries, and active spend limits for this connection. | `quotes:read`, `orders:read`, or `orders:write` | true | false |

`send_cookies` places a real card hold. Pass a unique `idempotency_key` and reuse it on retries with the same payload so a retry does not create a second order or hold.

A person approves every order before it is placed with Crumbl. Poll `get_order_status` while the status is `processing`, and stop on `placed`, `failed`, or `cancelled`. While an order is `processing`, `status_message` reads "Confirmed, being prepared", and the sender gets one confirmation email. Only the card hold is in place until the order is placed.

## Registry manifest & Claude plugin

- [`server.json`](./server.json) is the Official MCP Registry manifest for `com.cookiestapi/cookiest` (v1.2.1). It points at `https://cookiestapi.com/api/mcp` with OAuth 2.1 auto-discovery.
- [`plugins/cookiest/`](./plugins/cookiest/) is the Claude plugin bundle containing `.claude-plugin/plugin.json`, `.mcp.json`, and the `send-cookies` and `gift-list` skills.

## Links

- [Cookiest](https://cookiestapi.com)
- [Docs](https://cookiestapi.com/docs)
- [llms.txt](https://cookiestapi.com/llms.txt)
- [OpenAPI](https://cookiestapi.com/openapi.json)
- [mcpservers.org listing](https://mcpservers.org/servers/benbetterai-org/cookiest-mcp)
- [Privacy](https://cookiestapi.com/privacy)
- [Terms](https://cookiestapi.com/terms)

Support: [support@cookiestapi.com](mailto:support@cookiestapi.com)

## License

MIT. See [LICENSE](./LICENSE).
