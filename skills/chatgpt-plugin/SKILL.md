---
name: chatgpt-plugin
description: Build, connect, or troubleshoot a private ChatGPT plugin backed by a custom MCP server, including tunnel selection, OAuth discovery, callbacks, and tool verification.
---

# Private ChatGPT plugin

## Start with one useful read

Trace an existing app operation and its permission checks. For a demo, use synthetic records, an isolated account with minimal privileges and a server-side kill switch. If login needs email, capture it in loopback-only Mailpit with forwarding disabled. Keep credentials, codes and cookies out of logs, screenshots and chat.

Define narrow tool schemas and accurate annotations. Enforce user and record access server-side. If writes are requested, start with an idempotent proposal tool marked as a write. Preview the exact change and require explicit authorization before creating one pending proposal. Leave approval and application to the source app.

## Choose how ChatGPT reaches the server

Check workspace access and reuse approved infrastructure. Obtain authorization before exposing a service or changing cloud resources.

- [Secure MCP Tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels) keeps MCP private. Check the target workspace association, tunnel permissions and running client. Verify browser access to the OAuth server separately.
- For a local demo with a stable public URL, a named [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/routing-to-tunnel/) can use the app’s OAuth without paid Access enrollment. Authenticate the tunnel connector separately. Anyone can reach the hostname.
- For continuous availability, host the server on managed HTTPS.

For public HTTPS, allowlist the host and expose only the configured Streamable HTTP endpoint (often `/mcp`) and required OAuth routes. Keep the app UI, admin pages and mailbox private. Check that discovery returns JSON through the public route without an intervening login page.

## Check [MCP authorization](https://modelcontextprotocol.io/specification/latest/basic/authorization)

1. An unauthenticated protected request should return `401` with `WWW-Authenticate: Bearer resource_metadata="…"`. Follow that URL. Match the canonical HTTPS `resource` across authorization, token exchange and token audience. Match `authorization_servers` to the discovered `issuer` exactly.
2. Check that the issuer metadata includes reachable authorization and token endpoints. Use an established OAuth provider. Advertise and enforce PKCE `S256`. Validate token authenticity, issuer, audience, lifetime and scopes on every protected request.
3. Match [ChatGPT’s client mode](https://developers.openai.com/plugins/build/auth) to discovery. Prefer client metadata documents when supported. For a pinned public client, configure the same predefined client ID on both sides, token authentication `none` and no secret. Advertise `registration_endpoint` only for supported dynamic registration (DCR).
4. After discovery, allowlist only the exact redirect URI shown by ChatGPT. New connections use the stable callback with RFC 9207 issuer identification and a unique callback otherwise. If discovery advertises `authorization_response_iss_parameter_supported`, verify that actual success and error redirects return `iss` exactly matching the issuer. Avoid logging the full callback URL with a live code.

## [Connect and verify](https://developers.openai.com/plugins/deploy/connect-chatgpt)

Test initialization, tool listing, denied access and a read locally. In ChatGPT Plugins choose **Add custom MCP server**, select the tunnel or full HTTPS endpoint, configure OAuth and choose **Create as a plugin**. Review tools, install and invoke the plugin in a fresh chat.

- If ChatGPT still tries DCR after a client change, recheck live metadata, refresh the connection and verify the selected mode. Recheck the callback after rediscovery.
- If login loops after a restart, try a fresh browser session to rule out stale cookies. For Chrome form POSTs with `Origin: null`, check [Referrer-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Referrer-Policy). For a same-origin form using `no-referrer`, try `same-origin` on that page. Keep strict origin and CSRF checks.

Compare the ChatGPT read with the source app. For an authorized proposal, verify exactly one pending record and unchanged approved data before any retry. Report local and ChatGPT results separately. At demo shutdown, stop only the temporary processes you started and verify temporary access is closed.
