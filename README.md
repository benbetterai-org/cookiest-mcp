# Cookiest MCP

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/benbetterai-org/cookiest-mcp)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-benbetterai-org-cookiest-mcp-c018d8d3/badge.svg)](https://www.tensorblock.co/mcp/servers/github-benbetterai-org-cookiest-mcp-c018d8d3)


Cookiest is a Crumbl cookie delivery REST API and remote MCP server for B2B gifting. Connect Claude, Cursor, or any Streamable HTTP MCP client and send warm Crumbl cookie boxes with local delivery from the nearest Crumbl store, same-day or scheduled ahead (Monday through Saturday).

Cookiest is independent and not affiliated with Crumbl.

- Website: https://cookiestapi.com
- MCP endpoint: `https://cookiestapi.com/api/mcp` (Streamable HTTP)
- REST base URL: `https://cookiestapi.com/api/v1`
- Auth: `Authorization: Bearer <COOKIEST_API_KEY>`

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

## Quickstart

1. Get an API key at [https://cookiestapi.com](https://cookiestapi.com). Sign in, open your [account](https://cookiestapi.com/account), and create a key. Keys start with `ck_` and are shown once.
2. Add a card on [https://cookiestapi.com/account](https://cookiestapi.com/account). Orders require a saved payment method.
3. Connect your MCP client to `https://cookiestapi.com/api/mcp` with `Authorization: Bearer <COOKIEST_API_KEY>`.
4. Optionally call `get_weekly_menu` to view a store's live flavors and photos, then call `get_quote`, `send_cookies` with an `idempotency_key`, and poll `get_order_status`.

An AI agent with its own inbox can also self-sign up through the REST API. See [llms.txt](https://cookiestapi.com/llms.txt) for that flow.

## MCP configuration

Replace `<COOKIEST_API_KEY>` with your key. Do not commit the key.

### Cursor

Add this to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "cookiest": {
      "type": "http",
      "url": "https://cookiestapi.com/api/mcp",
      "headers": {
        "Authorization": "Bearer <COOKIEST_API_KEY>"
      }
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http cookiest https://cookiestapi.com/api/mcp \
  --header "Authorization: Bearer <COOKIEST_API_KEY>"
```

### Claude Desktop

Claude Desktop can reach a remote Streamable HTTP server through the `mcp-remote` bridge. Add this to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "cookiest": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://cookiestapi.com/api/mcp",
        "--header",
        "Authorization: Bearer <COOKIEST_API_KEY>"
      ]
    }
  }
}
```

If your Claude Desktop build supports remote HTTP servers directly, use the same URL and `Authorization` header as the Cursor config above.

### Generic Streamable HTTP clients

```json
{
  "mcpServers": {
    "cookiest": {
      "type": "http",
      "url": "https://cookiestapi.com/api/mcp",
      "headers": {
        "Authorization": "Bearer <COOKIEST_API_KEY>"
      }
    }
  }
}
```

The same Bearer key works for REST requests to `https://cookiestapi.com/api/v1`.

## Tools

| Tool | What it does | readOnlyHint | destructiveHint |
| --- | --- | --- | --- |
| `get_weekly_menu` | On-demand lookup of the nearest Crumbl store's live weekly and classic flavors, including `image_url`, `description`, `extra_cents`, and `sold_out`. Same inputs as `GET /api/v1/menu`. | true | false |
| `get_quote` | Checks delivery and returns a free quote, itemized price breakdown, and hold ceiling. Supports optional per-pack `flavors`. Same inputs as `POST /api/v1/quotes`. | true | false |
| `send_cookies` | Places a hold on the saved card and creates an order. Charges a real card. Supports optional per-pack `flavors` (defaults to curated weekly mix). Same inputs as `POST /api/v1/orders`, plus optional `idempotency_key`. | false | true |
| `get_order_status` | Returns order status, a friendly `status_message`, and totals for one order ID. Problem orders include `next_action`. | true | false |
| `list_orders` | Lists this key's orders, newest first. Optional `limit`, default 20, max 50. | true | false |
| `request_order_support` | Emails support about one order. Same rules as `POST /api/v1/orders/{id}/support`. | false | false |
| `get_card_update_link` | Mints a Stripe Checkout URL so a human can save or replace the card. | false | false |

`send_cookies` places a real card hold. Pass a unique `idempotency_key` and reuse it on retries with the same payload so a retry does not create a second order or hold.

A person approves every order before it is placed with Crumbl. Poll `get_order_status` while the status is `processing`, and stop on `placed`, `failed`, or `cancelled`. While an order is `processing`, `status_message` reads "Confirmed, being prepared", and the sender gets one confirmation email. Only the card hold is in place until the order is placed.

## Registry manifest

[`server.json`](./server.json) is the Official MCP Registry manifest for `com.cookiestapi/cookiest`. It points at the remote Streamable HTTP endpoint `https://cookiestapi.com/api/mcp` and declares a required secret `Authorization` header.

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
