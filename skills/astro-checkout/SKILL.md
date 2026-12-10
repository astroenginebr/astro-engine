---
name: astro-checkout
description: Build and integrate a commercial Astro checkout using the authenticated remote MCP tools. Use when creating Astro products, plans or prices, editing CheckoutDocument, managing checkout assets, previewing, requesting publication, configuring a gateway, or integrating an app with the Astro SDK, API and webhooks.
---

# Astro checkout workflow

Use the Astro MCP tools as the source of truth. Do not invent endpoints, fields, events, block properties, products, prices, plans, gateway capabilities, or publication state.

1. Confirm the user's commercial requirements and connect the Astro account through OAuth.
2. List existing products before creating new resources. For recurring products, create the plan before its price.
3. Configure a gateway only with `astro_start_gateway_setup`. Never ask for, receive, store, or echo gateway credentials.
4. Read the current checkout document and revision immediately before editing.
5. Prefer `astro_patch_checkout_document` for focused edits. Arrays are replaced, so send the complete desired array. Use a new stable idempotency key for each intended mutation and reuse it only for retries.
6. Upload images through `astro_upload_checkout_asset` and use the returned public URL in supported media properties.
7. Run `astro_validate_checkout`, resolve errors, and open `astro_get_checkout_preview` for human visual review.
8. Use `astro_request_checkout_publication`; never claim the checkout is published until `astro_get_publication_status` returns `approved`.
9. Use `astro_get_integration_guide` for current SDK/API/webhook instructions. Keep secrets server-side, verify webhook HMAC against the raw body, deduplicate by event ID, and grant access from signed webhooks rather than browser redirects.

Human approval is mandatory for publication. A request becomes stale if its checkout revision changes. The user can revoke this agent connection at any time in the Astro panel under Desenvolvedores → Agentes e publicações.
