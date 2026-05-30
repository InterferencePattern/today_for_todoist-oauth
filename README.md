# todoist-one-oauth

OAuth 2.0 Client ID Metadata Documents for the **Today for Todoist** Connect IQ apps.

These tiny JSON files are the `client_id` values for the PKCE OAuth flow against Todoist. The `.prg` shipped on the watch references one of these URLs as its `client_id`; Todoist fetches the document at consent time and at token-exchange time to verify the client's identity and allowed redirect URIs.

| File | Hosted URL (= its own `client_id`) | Used by | Scope |
|---|---|---|---|
| [`free.json`](free.json) | `https://interferencepattern.github.io/today_for_todoist-oauth/free.json` | Today for Todoist (free) | `data:read` |
| [`pro.json`](pro.json) | `https://interferencepattern.github.io/today_for_todoist-oauth/pro.json` | Today for Todoist Pro | `data:read_write` |

## Hosting requirements

- Served over HTTPS
- Publicly readable, no auth
- Stable URL — existing installs depend on the URL not changing
- `Content-Type: application/json` (GitHub Pages serves this automatically)

## Field reference

- `client_id` — equal to the URL of the document itself (self-referential per the OAuth Client ID Metadata Document extension)
- `application_type: "native"` — Connect IQ app is a native client, not a browser-based JS client
- `token_endpoint_auth_method: "none"` — public client; the PKCE verifier substitutes for a shared secret
- `redirect_uris` — both `https://localhost/` (what the app sends to `makeOAuthRequest`) and `gcm://oauth` (which the Garmin SDK may silently substitute on the token-exchange leg)
