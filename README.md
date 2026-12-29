# Cookiest MCP

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/benbetterai-org/cookiest-mcp)

Cookiest is a Crumbl cookie delivery REST API and remote MCP server for B2B gifting. Connect Claude Desktop, Claude Web, Cursor, Hermes, ChatGPT, or any Streamable HTTP MCP client and send warm Crumbl cookie boxes with local delivery from the nearest Crumbl store, same-day or scheduled ahead (Monday through Saturday).

Cookiest is independent and not affiliated with Crumbl.

- Website: https://cookiestapi.com
- MCP endpoint: `https://cookiestapi.com/api/mcp` (Streamable HTTP)
- REST base URL: `https://cookiestapi.com/api/v1`
- Auth: **MCP OAuth 2.1** (RFC 9728, RFC 8414, RFC 7591 Dynamic Client Registration, PKCE `S256`, RFC 8707 resource binding) or optional `Authorization: Bearer <COOKIEST_API_KEY>`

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
| `quotes:read` | `check_coverage`, `get_weekly_menu`, `get_quote` (required base scope) |
| `orders:write` | `send_cookies`, `get_order_status`, `request_order_support`, `get_card_update_link` |
| `orders:read` | `get_order_status`, `list_orders` |

Every OAuth grant can be disconnected independently on [https://cookiestapi.com/account](https://cookiestapi.com/account).

## Tools

| Tool | What it does | Scope | readOnlyHint | destructiveHint |
| --- | --- | --- | --- | --- |
| `check_coverage` | Checks whether a local Crumbl store delivers to a US ZIP or street address, with nearest store name and estimated fee. Same inputs as public `GET /api/v1/coverage`. | `quotes:read` | true | false |
| `get_weekly_menu` | On-demand lookup of the nearest Crumbl store's live weekly and classic flavors, including `image_url`, `description`, `extra_cents`, and `sold_out`. Same inputs as `GET /api/v1/menu`. | `quotes:read` | true | false |
| `get_quote` | Checks delivery and returns a free quote, itemized price breakdown, and hold ceiling. Supports optional per-pack `flavors`. Same inputs as `POST /api/v1/quotes`. | `quotes:read` | true | false |
| `send_cookies` | Places a hold on the saved card and creates an order. Charges a real card. Supports optional per-pack `flavors` (defaults to curated weekly mix). Same inputs as `POST /api/v1/orders`, plus optional `idempotency_key`. | `orders:write` | false | true |
| `get_order_status` | Returns order status, a friendly `status_message`, and totals for one order ID. Problem orders include `next_action`. | `orders:read` or `orders:write` | true | false |
| `list_orders` | Lists this account's orders, newest first. Optional `limit`, default 20, max 50. | `orders:read` | true | false |
| `request_order_support` | Emails support about one order. Same rules as `POST /api/v1/orders/{id}/support`. | `orders:write` | false | false |
| `get_card_update_link` | Mints a Stripe Checkout URL so a human can save or replace the card. | `orders:write` | false | false |

`send_cookies` places a real card hold. Pass a unique `idempotency_key` and reuse it on retries with the same payload so a retry does not create a second order or hold.

A person approves every order before it is placed with Crumbl. Poll `get_order_status` while the status is `processing`, and stop on `placed`, `failed`, or `cancelled`. While an order is `processing`, `status_message` reads "Confirmed, being prepared", and the sender gets one confirmation email. Only the card hold is in place until the order is placed.

## Registry manifest

[`server.json`](./server.json) is the Official MCP Registry manifest for `com.cookiestapi/cookiest` (v1.1.0). It points at the remote Streamable HTTP endpoint `https://cookiestapi.com/api/mcp` with OAuth 2.1 auto-discovery.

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
