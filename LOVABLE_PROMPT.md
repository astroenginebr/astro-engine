# Integrate this application with Astro Engine

> Tip: connect Lovable to the Astro MCP server (`https://api.astroengine.com.br/mcp`) so the agent can also create the offer and the checkout for you. This prompt covers the app-side integration.

Implement the Astro integration only in the server-side layer (Supabase Edge Function or another backend). Ask me for the checkout identifier and use the official Astro integration guide at https://astroengine.com.br/docs/desenvolvedores/.

Requirements:

- Create checkout sessions on the backend and return only the client-safe session data to the browser.
- Store API credentials and webhook secrets in the platform secret manager, never in frontend environment variables.
- Add a webhook endpoint that validates `Astro-Signature` as HMAC-SHA256 over the unmodified raw request body before parsing JSON.
- Deduplicate effects using `Astro-Event-Id` and make handlers idempotent.
- Associate the application's user with the payment using the documented `externalReference` field.
- Grant, update, or revoke access from verified webhook events, never from a success redirect or browser event.
- Preserve the current application interfaces. Show clear loading, retry, pending-payment, approved, and rejected states.
- Do not invent Astro endpoints, payload fields, event names, or SDK methods. Stop and ask for the official documentation if a required contract is missing.
