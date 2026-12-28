# Cookiest MCP

Cookiest is a Crumbl cookie delivery REST API and remote MCP server for B2B gifting. Connect Claude, Cursor, or any Streamable HTTP MCP client and send warm Crumbl cookie boxes nationwide.

Cookiest is independent and not affiliated with Crumbl.

- Website: https://cookiestapi.com
- MCP endpoint: `https://cookiestapi.com/api/mcp` (Streamable HTTP)
- REST base URL: `https://cookiestapi.com/api/v1`
- Auth: `Authorization: Bearer <COOKIEST_API_KEY>`

## Pricing

During beta, pricing is 100% pass-through. You pay Crumbl's exact total: cookies, Crumbl delivery, local tax, and a 15% driver tip. The Cookiest fee is $0.00.

A free quote returns the price breakdown and `max_total_cents`, the most that can be held on the saved card. Choose packs of 4, 6, or 12. Cookiest picks this week's flavors. The sender picks the delivery day, and a box note can be up to 150 characters.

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
4. Call `get_quote`, then `send_cookies` with an `idempotency_key`, then poll `get_order_status`.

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
| `get_quote` | Checks delivery and returns a free quote, price breakdown, and hold ceiling. Same inputs as `POST /api/v1/quotes`. | true | false |
| `send_cookies` | Places a hold on the saved card and creates an order. Charges a real card. Same inputs as `POST /api/v1/orders`, plus optional `idempotency_key`. | false | true |
| `get_order_status` | Returns order status and totals for one order ID. Problem orders include `next_action`. | true | false |
| `list_orders` | Lists this key's orders, newest first. Optional `limit`, default 20, max 50. | true | false |
| `request_order_support` | Emails support about one order. Same rules as `POST /api/v1/orders/{id}/support`. | false | false |
| `get_card_update_link` | Mints a Stripe Checkout URL so a human can save or replace the card. | false | false |

`send_cookies` places a real card hold. Pass a unique `idempotency_key` and reuse it on retries with the same payload so a retry does not create a second order or hold.

A person approves every order before it is placed with Crumbl. Poll `get_order_status` while the status is `processing`, and stop on `placed`, `failed`, or `cancelled`.

## Registry manifest

[`server.json`](./server.json) is the Official MCP Registry manifest for `com.cookiestapi/cookiest`. It points at the remote Streamable HTTP endpoint `https://cookiestapi.com/api/mcp` and declares a required secret `Authorization` header.

## Links

- [Cookiest](https://cookiestapi.com)
- [Docs](https://cookiestapi.com/docs)
- [llms.txt](https://cookiestapi.com/llms.txt)
- [OpenAPI](https://cookiestapi.com/openapi.json)
- [Privacy](https://cookiestapi.com/privacy)
- [Terms](https://cookiestapi.com/terms)

Support: [support@cookiestapi.com](mailto:support@cookiestapi.com)

## License

MIT. See [LICENSE](./LICENSE).
