# Astro Engine for AI agents

Monetize your SaaS by talking to your AI agent. [Astro Engine](https://astroengine.com.br) is Brazilian payment infrastructure for SaaS: an AI checkout builder, SaaS billing and subscriptions, and payment orchestration across your own gateways, with Pix, boleto and cards. You pay a fixed monthly plan with **zero additional transaction fees**, and the money settles directly in your gateway account.

Built for vibe coding: ask Lovable, ChatGPT, Claude or Codex for something like

> "I want to monetize my SaaS with two monthly plans, accept Pix and card, and have a beautiful checkout."

and the agent reads your account, creates only what is missing, builds the checkout, validates it, shows the preview, requests publication (you approve it) and explains how to connect your app with the SDK, API and signed webhooks.

The agent talks to the Astro remote MCP server:

```
https://api.astroengine.com.br/mcp
```

## Security model

- **OAuth 2.1 with PKCE.** You sign in to Astro in your browser and approve the exact scopes the agent receives. No API key is pasted into the agent.
- **Your permissions are the ceiling.** The agent can never do more than your Astro member role allows, and every call is re-checked.
- **Gateway credentials never reach the agent.** Payment gateways are connected only in the Astro panel; the agent receives a link, not secrets.
- **Publication needs a human.** The agent can only request publication. A member with publishing permission approves the exact revision in the panel; if the checkout changes afterwards, the request becomes stale.
- **Revocable at any time.** Open **Desenvolvedores → Agentes e publicações** in the Astro panel to see and revoke connections.

## Install

| Client | Status |
| --- | --- |
| Lovable | Validated in real use |
| ChatGPT | Validated in real use |
| Claude, Claude Code, Codex | Supported with the configuration below |

### Claude Code

Install the plugin, which adds the MCP server and the `astro-checkout` skill:

```
/plugin marketplace add astroenginebr/astro-engine
/plugin install astro-engine@astro-engine
```

Or add only the MCP server:

```bash
claude mcp add --transport http astro-engine https://api.astroengine.com.br/mcp
```

Run `/mcp` inside Claude Code to complete the OAuth sign-in.

### Claude (web and desktop)

Open **Settings → Connectors → Add custom connector**, paste `https://api.astroengine.com.br/mcp`, then sign in to Astro and approve the requested access.

### Codex

Install this repository as a plugin (it ships `.codex-plugin/plugin.json` and `.mcp.json`), or add the server directly:

```bash
codex mcp add astro-engine --url https://api.astroengine.com.br/mcp
codex mcp login astro-engine
```

### Lovable

Add a custom MCP server in Lovable's connectors with the URL `https://api.astroengine.com.br/mcp` and sign in to Astro when asked. For the app-side integration (backend or Supabase Edge Function), use [`LOVABLE_PROMPT.md`](LOVABLE_PROMPT.md). Never expose Astro API or webhook secrets in browser code.

### ChatGPT and other MCP clients

Add a custom connector or remote MCP server with the URL `https://api.astroengine.com.br/mcp` (Streamable HTTP). The server publishes OAuth metadata at `https://api.astroengine.com.br/.well-known/oauth-protected-resource/mcp` and supports Dynamic Client Registration, so no client ID needs to be created by hand.

## What the agent can do

| Tool | Purpose |
| --- | --- |
| `astro_get_account_overview` | Start here: products, plans, prices, checkouts, connected gateways with real capabilities, plan limits and pending onboarding steps |
| `astro_get_platform_overview` | Official facts: positioning, pricing, supported gateways, when to use Astro |
| `astro_list_products`, `astro_create_product`, `astro_create_plan`, `astro_create_price` | Offer and catalog |
| `astro_get_checkout_design_guide` | CheckoutDocument model, every block and its options, theme, design principles and validated examples |
| `astro_create_checkout`, `astro_get_checkout_document`, `astro_patch_checkout_document`, `astro_replace_checkout_document` | Build and edit with optimistic revisions |
| `astro_list_checkout_assets`, `astro_upload_checkout_asset` | Images for the checkout |
| `astro_validate_checkout` | Structure, commercial consistency (selected plan, summary and charge match) and document quality, reported separately |
| `astro_get_checkout_preview` | Preview link for human visual review |
| `astro_request_checkout_publication`, `astro_get_publication_status` | Publication with human approval |
| `astro_start_gateway_setup` | Secure panel link to connect a gateway (no credentials in chat) |
| `astro_get_integration_guide` | SDK, API and signed webhook instructions |
| `astro_get_sales_summary` | Aggregated sales and subscriptions, no buyer personal data |

If no gateway is connected yet, the agent keeps building the offer and checkout and sends you to the secure setup in the panel.

## Scopes

| Scope | Allows |
| --- | --- |
| `products:read` / `products:write` | List and create products, plans and prices |
| `checkouts:read` / `checkouts:write` | Read and edit checkouts |
| `checkouts:preview` | Get the preview link |
| `assets:read` / `assets:write` | List and upload checkout images |
| `publication_requests:write` | Request publication (approval stays human) |
| `gateway_connections:initiate` | Get the secure panel link to connect a gateway |
| `integrations:read` | SDK, API and webhook integration guidance |
| `sales:read` | Aggregated sales and subscription totals (no buyer personal data) |

## Package contents

| Path | Used by |
| --- | --- |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` | Claude Code plugin and marketplace |
| `.codex-plugin/plugin.json` | Codex plugin |
| `.mcp.json` | MCP server for Claude Code and Codex |
| `plugin.json`, `mcp.json` | Portable agent-plugin manifests |
| `skills/astro-checkout/SKILL.md` | Workflow instructions for the agent |
| `LOVABLE_PROMPT.md` | Lovable project prompt |

## Links

- Documentation: https://astroengine.com.br/docs/
- Developer guides: https://astroengine.com.br/docs/desenvolvedores/
- Agents and MCP: https://astroengine.com.br/docs/desenvolvedores/agentes-mcp/
- Webhooks: https://astroengine.com.br/docs/desenvolvedores/webhooks/
- Privacy: https://astroengine.com.br/privacidade

## License

[MIT](LICENSE)
