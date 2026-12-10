# Astro Engine for AI agents

Connect AI agents to [Astro Engine](https://astroengine.com.br) to create products, plans and prices, build and edit checkouts, upload checkout assets, preview changes, request publication and integrate applications with the SDK, API and signed webhooks.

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

### ChatGPT and other MCP clients

Add a custom connector or remote MCP server with the URL `https://api.astroengine.com.br/mcp` (Streamable HTTP). The server publishes OAuth metadata at `https://api.astroengine.com.br/.well-known/oauth-protected-resource/mcp` and supports Dynamic Client Registration, so no client ID needs to be created by hand.

### Lovable

Lovable projects integrate Astro from their backend (for example a Supabase Edge Function). Paste [`LOVABLE_PROMPT.md`](LOVABLE_PROMPT.md) into the project. Never expose Astro API or webhook secrets in browser code.

## Commercial workflow

Connect account → connect a gateway in the panel → create products, plans and prices → build the checkout → upload assets → validate and preview → request publication → a human approves → integrate the SDK/API and signed webhooks.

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
- Webhooks: https://astroengine.com.br/docs/desenvolvedores/webhooks/
- Privacy: https://astroengine.com.br/privacidade

## License

[MIT](LICENSE)
