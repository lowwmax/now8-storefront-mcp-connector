<div align="center">

<img src="assets/icon-now8.png" alt="now8" width="96" height="96">

# now8 Storefront MCP Server

**Build a custom website on top of your now8 store, with your AI assistant.**

[![MCP](https://img.shields.io/badge/MCP-remote%20server-blue)](https://modelcontextprotocol.io)
[![Auth](https://img.shields.io/badge/auth-OAuth%202.1%20%2B%20PKCE-green)](#authentication)
[![Test mode](https://img.shields.io/badge/orders-test%20mode%20only-orange)](#safe-by-design)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![now8 Storefront: Add to Replit](assets/add-to-replit.svg)](https://replit.com/integrations?mcp=eyJkaXNwbGF5TmFtZSI6Im5vdzggU3RvcmVmcm9udCIsImJhc2VVcmwiOiJodHRwczovL3N0b3JlZnJvbnQtbWNwLnZpcmlmaS54eXovbWNwIn0=)

[Website](https://numetric.work) · [Privacy](https://help.numetric.work/en/articles/12888838-privacy-policy) · [Terms](https://help.numetric.work/en/articles/12888765-terms-and-conditions) · [Support](https://help.numetric.work)

</div>

---

A [Model Context Protocol](https://modelcontextprotocol.io) server for **now8**, the online-store
platform of [NuMetric.work](https://numetric.work). Connect it while you build a store's website: your
AI assistant reads the store's real setup and catalog, creates the site's test API key, and tests
sign-in, checkout and bookings end to end in **test mode**, without sending a real SMS or taking a
real order.

```
https://storefront-mcp.virifi.xyz/mcp
```

The finished website does not use this server. It calls the now8 Storefront REST API directly from
the shopper's browser with a publishable key. This server is for building and testing that site.

## What you can ask

- *"What does my store support, and which pages does the site need?"*
- *"Build a product page for the sticky notes, with the variant picker."*
- *"Create a test publishable key and put it in the site config."*
- *"Sign in as a test shopper, add two notebooks to the cart and place a test order."*
- *"Show me the free booking slots for Saturday with any staff member."*
- *"Register my server's webhook and send it a test event."*

## Install

### Claude (web, Desktop, Code)

Settings → **Connectors** → **Add custom connector** → paste:

```
https://storefront-mcp.virifi.xyz/mcp
```

Click **Connect** and sign in with your NuMetric email, password and region.

### Claude Code (CLI)

```bash
claude mcp add --transport http now8-storefront https://storefront-mcp.virifi.xyz/mcp
```

### Cursor / Windsurf / VS Code

```json
{
  "mcpServers": {
    "now8-storefront": {
      "url": "https://storefront-mcp.virifi.xyz/mcp"
    }
  }
}
```

### Replit

Click **[Add to Replit](https://replit.com/integrations?mcp=eyJkaXNwbGF5TmFtZSI6Im5vdzggU3RvcmVmcm9udCIsImJhc2VVcmwiOiJodHRwczovL3N0b3JlZnJvbnQtbWNwLnZpcmlmaS54eXovbWNwIn0=)**, or in Replit go to Settings → **Integrations** → **Your integrations** →
**Add custom** → **Add personal MCP server** and paste the endpoint above. Click **Test & save**, then
**Authorize** and sign in with your NuMetric account. Replit Agent can then use the tools while it
builds your site.

### Any other MCP client

Point it at the Streamable HTTP endpoint above. The server advertises OAuth 2.1 discovery
(RFC 9728 / RFC 8414), so compliant clients start the sign-in flow on their own.

## Requirements

- A **NuMetric.work** account with a now8 online store.
- Your **region** (Jordan or Global).
- An MCP client that supports remote servers with OAuth.

NuMetric keeps one session per account: connecting here signs that account out of its other
NuMetric sessions, and signing in elsewhere asks you to reconnect.

## How a build goes

1. `list_businesses` → `select_business`: choose the store.
2. `get_store_capabilities`: store types, currency, languages, payment and shipping modes, test
   numbers, and the pages the site must have.
3. `get_integration_guide` for each topic the site needs (auth, catalog, checkout, payments,
   booking, subscriptions, webhooks, test mode, Arabic/RTL).
4. Read real data: `list_products`, `list_categories`, `get_product`, `list_plans`.
5. `create_api_key` (publishable, test mode) and put it in the site code.
6. Build the pages. Price carts with `quote_cart`; never compute totals in the browser.
7. Test end to end with the shopper tools: `request_otp` → `verify_otp` → order or booking.
8. Optionally `create_webhook_endpoint` to receive order events on your server.
9. Go live: the merchant creates a live key in NuMetric and the site switches to it.

The full REST contract is available to the assistant as the resource
`now8://storefront/openapi.yaml`.

## Safe by design

- **Test mode only for shopper actions.** Sign-in codes, orders, bookings and payments run with a
  test key: no SMS is sent (test numbers take a fixed code), payments go to the gateway sandbox, and
  test orders are kept apart from live ones and deleted after 30 days.
- **No live keys.** This server creates test publishable keys only, and never accepts a key you paste.
  Live keys are created by the merchant in NuMetric.
- **Secrets never pass through the chat.** Shopper session tokens are held by the server. A webhook's
  signing secret is never returned in a tool result: you get a one-time link, open it in the browser
  you connected with, and see the secret once.
- **Your permissions apply.** Every call acts as your NuMetric account on the store you selected.

## Tools

<details>
<summary><b>Session</b> (4)</summary>

| Tool | Does |
| --- | --- |
| `list_businesses` | Lists the stores on your account |
| `select_business` | Chooses the store every other tool acts on |
| `get_session_status` | Shows the region, active store and what the server holds for you |
| `clear_customer_session` | Signs the test shopper out |

</details>

<details>
<summary><b>Store and catalog</b> (12)</summary>

| Tool | Does |
| --- | --- |
| `get_store_capabilities` | Everything needed to plan the site — call first |
| `get_integration_guide` | A guide and code snippets for one topic |
| `get_store_profile` | Public profile: name, logo, currency, payment modes |
| `get_store_settings` | Theme, delivery and booking hours, by store URL |
| `get_store_settings_with_staff` | Settings plus the bookable staff list |
| `list_products` | Products or services, with category filter and search |
| `get_product` | One product or service in full |
| `get_variant` | Price, stock and images for one variant |
| `list_categories` | Categories with item counts |
| `list_bundles` | Bundle products |
| `list_digital_products` | Digital products |
| `list_plans` | Subscription plans |

</details>

<details>
<summary><b>Shopper flow, test mode</b> (20)</summary>

| Tool | Does |
| --- | --- |
| `request_otp` / `verify_otp` | Test shopper sign-in (fixed code, no SMS) |
| `get_current_customer` | The signed-in test shopper |
| `quote_cart` | Server-priced cart: lines, tax, discount, shipping, total |
| `quote_shipping` | Delivery fee for an address |
| `apply_discount_code` | What a discount code gives |
| `create_product_order` | Places a test order |
| `create_service_order` | Books and pays for services (test) |
| `create_digital_order` / `update_digital_order` | Digital purchases and plan subscriptions (test) |
| `get_payment_status` | Result of a card payment, for the confirmation page |
| `list_product_orders` / `list_service_orders` / `list_digital_orders` | The test shopper's orders |
| `get_shipment_status` | Delivery tracking |
| `get_staff_slots` / `get_any_staff_slots` / `get_weekly_availability` | Free booking slots |
| `assign_any_staff` | Picks the staff member for an "any staff" slot |
| `reschedule_booking` | Moves a booking |

</details>

<details>
<summary><b>Keys, links and webhooks</b> (12)</summary>

| Tool | Does |
| --- | --- |
| `list_api_keys` | The store's keys (values never returned) |
| `create_api_key` | Creates a test publishable key |
| `rotate_api_key` / `revoke_api_key` | Replaces or revokes a key |
| `create_short_url` / `resolve_short_url` | Short share links for store pages |
| `list_webhook_endpoints` | The store's webhooks |
| `create_webhook_endpoint` | Registers a test webhook; the secret comes as a one-time link |
| `update_webhook_endpoint` | Changes URL, events, description or enabled state |
| `delete_webhook_endpoint` | Deletes a webhook |
| `send_test_webhook_event` | Sends a signed `webhook.test` event now |
| `list_webhook_deliveries` | The delivery log |

</details>

Every tool carries MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`,
`openWorldHint`). The full tool schema is in [`mcp-schema.json`](mcp-schema.json) and live at
`https://storefront-mcp.virifi.xyz/.well-known/mcp/server-card.json`.

## Authentication

OAuth 2.1 with PKCE (S256). Clients can register dynamically or use a Client ID Metadata Document.
You sign in with your NuMetric account on the server's own page; your password is never seen by the
AI client, and the server keeps your NuMetric session encrypted.

## About this repository

This repository holds the public listing files for the hosted server (this README, `server.json`
for the [MCP Registry](https://registry.modelcontextprotocol.io), the icon and the tool schema). The
server itself is operated by VIRIFI Technologies Ltd for NuMetric.

## Support

[help.numetric.work](https://help.numetric.work)

## License

[MIT](LICENSE) © 2026 VIRIFI Technologies Ltd
