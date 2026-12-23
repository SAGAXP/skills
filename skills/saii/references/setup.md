# Connecting an agent to SAii MCP

Use this when the user wants to connect an external agent or harness to SAii.
The connection uses a **personal MCP key** created by the user in the SAii
composer. The key is not a REST API key, and you must never create, request, or
print it during skill installation.

## 1. Get the SAii MCP endpoint

The SAii composer's "Tell your agent" prompt includes the MCP URL of the user's
workspace, ending in `/mcp` (for example `https://<their-saii-host>/mcp`). Use
that exact URL. If the prompt did not include it, ask the user for the HTTPS
endpoint of the SAii workspace they use. Do not guess a hostname and do not try
REST routes on the same host.

The endpoint is a Streamable HTTP MCP endpoint speaking JSON-RPC 2.0:
`initialize`, `tools/list`, and `tools/call`.

## 2. Have the user create a personal MCP key

Direct the user to the MCP key screen in the SAii composer:

1. Give the key a recognizable name for this agent or machine.
2. Choose the scope groups the agent needs (read and, only if the user wants
   the agent to modify content, write groups).
3. Choose the mandatory expiry (7, 30, or 90 days, or up to 1 year).
4. Copy the high-entropy secret shown **once** (it starts with `saii_mcp_`).

The secret is displayed only once. If the user shares it in chat or any other
unprotected place — including a resolved harness configuration dump, a local
debug endpoint such as `/api/config`, or a log — treat it as exposed: ask them
to revoke or rotate it in the composer and create a new one.

The user manages keys only in the SAii composer. There is no MCP tool or API
route for creating, editing, rotating, or revoking keys, and the agent must not
attempt to call one.

## 3. Store the key safely and configure the harness

Configure the MCP client to connect with the Streamable HTTP transport:

- **URL:** the HTTPS `/mcp` endpoint from step 1.
- **Authentication header:** `Authorization: Bearer <personal MCP key>`.
  Send it as a header only — never as a query parameter, cookie, or path
  segment.
- **No session cookie, no CSRF token.** The MCP key is the only credential
  needed for an external agent. It is rejected on REST routes.
- **Accept headers for Streamable HTTP:** allow both JSON and SSE responses
  (for example `Accept: application/json, text/event-stream`) so the client can
  process standard MCP responses and optional server-sent events.

Store the plaintext key only where the harness keeps secrets:

- the harness's vault or credential store, or
- an environment variable referenced by the MCP client configuration, or
- a protected file outside any repository (for example mode `0600`).

Never put the key in a repository, a committed config file, a prompt, a chat
message, a log, or a command line that gets saved in shell history. If the
harness writes a local config file, point it at an environment variable or
protected file instead of embedding the secret.

**Use the exact `/mcp` URL, with no query string.** Some harnesses append
transport parameters to MCP URLs; SAii answers `401` when the URL carries one.
If connecting fails with `401` while the key is valid, check that the harness
did not add a query parameter. For example, OpenCode's codemode appends
`?codemode=...`; a working OpenCode remote MCP entry keeps the exact URL,
disables OAuth and codemode, and reads the key from a protected file:

```json
{
  "mcp": {
    "servers": {
      "saii": {
        "type": "remote",
        "url": "https://<your-saii-host>/mcp",
        "oauth": false,
        "protocol": "legacy",
        "codemode": false,
        "headers": {
          "Authorization": "Bearer {file:~/.config/opencode/secrets/saii-mcp-key}"
        }
      }
    }
  }
}
```

The `{file:...}` path is resolved by the harness at runtime; keep the file
outside every repository and readable only by the user.

## 4. Verify the connection

Use the MCP client, not hand-written REST calls:

1. Send the MCP `initialize` request to `/mcp` with the bearer header.
2. Call `tools/list` and confirm the server returns tool names, descriptions,
   and schemas with `requiredScopes` metadata.
3. Only then tell the user the agent is connected.

**Never print the harness's resolved configuration to check the header.**
Local config endpoints (for example `/api/config`), environment dumps and
verbose logs can expand `{file:...}` or environment references and expose the
bearer key. Inspect only non-secret fields such as the URL and transport flags,
and never echo the resolved `Authorization` header or the `saii_mcp_...`
secret.

If `initialize` fails:

- **401 / authentication failure:** the key is missing, malformed, expired, or
  revoked — or the URL gained a query string (see section 3). Ask the user to
  check or rotate the key in the composer and update the vault entry. Do not
  retry with another route or include the key in output.
- **Network/TLS failure:** verify the exact HTTPS `/mcp` URL with the user;
  there is no REST fallback.

## 5. Scope changes

There is no runtime consent prompt and no conversational refresh for external
keys. If a call later fails for missing scope, ask the user to edit that key's
scope groups in the SAii composer (changes take effect immediately) or create a
new key, update the vault entry, and retry. Effective scopes always intersect
the key's scopes with the user's current rights and organization membership;
losing a right can shrink or block access on the next call.
