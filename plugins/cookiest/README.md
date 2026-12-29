# Cookiest Plugin

The Cookiest plugin connects to the remote Cookiest MCP server at `https://cookiestapi.com/api/mcp` and adds guided workflows for quoting, reviewing, and sending local US Crumbl cookie deliveries to one recipient or a list of recipients.

Cookiest is an independent service operated by benbetter ai, LLC and is not affiliated with Crumbl.

## What this plugin includes

- **Remote MCP server (`.mcp.json`)**: Connects over Streamable HTTP with OAuth 2.1 (PKCE, CIMD, and Dynamic Client Registration) so you do not need to copy or paste API keys.
- **`send-cookies` skill**: Guides single-recipient sends through coverage checks, optional flavor selection, free quotes, pre-order review with a box-note preview, explicit user confirmation, and status checks.
- **`gift-list` skill**: Guides multi-recipient B2B gifting by quoting every address first, presenting one combined summary with per-recipient hold ceilings, requiring explicit confirmation, and placing orders one by one with unique idempotency keys.

## How to use it

1. Install the plugin and connect your Cookiest account when prompted over OAuth 2.1.
2. Quotes, coverage checks, and weekly menu lookups are free (no card required up to 10 quotes per 24 hours).
3. Save a payment card at https://cookiestapi.com/account before confirming your first real order.
4. During beta, a human Cookiest operator reviews every order before store placement.

## Data sent to Cookiest

When you run tools through this plugin, the conversation sends only the inputs required for that request to `https://cookiestapi.com/api/mcp`: delivery ZIP or US street address, pack sizes and optional flavor picks, delivery date, and for orders the recipient name, 10-digit US phone number, optional box note, and optional driver instructions. Card numbers are never collected in chat and are handled by Stripe on `cookiestapi.com/account`. See https://cookiestapi.com/privacy for full data handling and retention details.

Support: support@cookiestapi.com
