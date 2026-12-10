---
name: astro-checkout
description: Monetize a SaaS or app with Astro Engine (Brazilian payment infrastructure, Pix, cards, subscriptions, zero additional transaction fees) through the authenticated remote MCP tools. Use when the user wants to sell plans or subscriptions, create Astro products, plans or prices, build or restyle a checkout, connect a gateway, publish a checkout, check sales, or integrate an app with the Astro SDK, API and webhooks.
---

# Astro checkout workflow

Astro Engine is checkout, subscription billing and multi-gateway orchestration on top of the merchant's own gateway (Asaas, Stripe, Mercado Pago, PayPal). Money settles in the merchant gateway account and Astro charges a fixed monthly plan with zero additional transaction fees. If the user asks what Astro is, how it charges or which gateways it supports, call `astro_get_platform_overview` instead of searching the web.

Use the MCP tools as the source of truth. Do not invent endpoints, fields, events, block properties, products, prices, plans, gateway capabilities or publication state.

## Flow for "monetize my app"

1. `astro_get_account_overview` first. Reuse existing products, plans, prices and gateways; read `pending` to know what blocks selling.
2. Confirm the offer with the user once (names, amounts, monthly or yearly). Create only what is missing: product → plans → recurring prices in minor units (R$ 59,90 = 5990). Respect the gateway minimum amount shown in the overview.
3. `astro_get_checkout_design_guide`, then `astro_create_checkout`. Set `isDefault` on the price the page should open with. For plans, use `plan_comparison` with `source: "catalog"` so the selected card, the summary and the charge always match.
4. Gateways: bind only gateways listed in `connectedGateways` with status `active` and the same environment as the checkout. Never reuse gateway ids from other checkouts. With no gateway connected, keep building without `settings.paymentFlow` and give the user the link from `astro_start_gateway_setup`. Never ask for, receive, store or echo gateway credentials, API keys or webhook secrets.
5. Edit with `astro_get_checkout_document` then `astro_patch_checkout_document` using the returned revision. Arrays are replaced whole, so send the complete desired array. Use a new stable idempotency key per intended mutation and reuse it only for retries.
6. Upload images with `astro_upload_checkout_asset` and use the returned public URL.
7. `astro_validate_checkout`: fix every `structure` or `commercial` error. `quality` warnings are advice. Validation does not judge aesthetics: send the user the `astro_get_checkout_preview` link and ask them to check desktop and mobile.
8. `astro_request_checkout_publication`. Never claim the checkout is published until `astro_get_publication_status` returns `approved`; a member approves it in the Astro panel.
9. `astro_get_integration_guide` for the app: create sessions on the server, keep secrets server-side, verify webhook HMAC over the raw body, deduplicate by event ID and release access from signed webhooks, not browser redirects.

## Design

Compose freely with the blocks in the design guide; the examples are starting points, not templates. Keep the checkout page short (6 to 10 blocks), one primary action, the brand accent only on the main button, trust blocks near payment, and real content only (no invented testimonials, numbers or deadlines).

## Data and safety

`astro_get_sales_summary` returns aggregated totals only. Human approval is mandatory for publication, and a request becomes stale if the checkout changes. The user can revoke this agent at any time in the Astro panel under Desenvolvedores → Agentes e publicações.
