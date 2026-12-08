---
sidebar_label: OAuth 2.0 & Connected Apps
title: OAuth 2.0, CLI & Coding Agents
---

# OAuth 2.0, CLI & Coding Agents

Doubleword includes a built-in OAuth 2.0 authorization server designed for developer CLIs, local and remote coding agents, and Model Context Protocol (MCP) clients. Instead of copying static `sk-...` API keys into shell profiles or `.env` files, users sign in through their browser and clients receive **short-lived 15-minute access tokens** backed by rotating refresh grants and one-click revocation.

:::tip Deploying in CI/CD or Cloud?
OAuth 2.0 user grants are designed for interactive tools acting on behalf of a person. For automated pipelines and backend services (GitHub Actions, Kubernetes, AWS, Google Cloud, Vercel), use **[OIDC Workload Identity Federation](/control-layer/usage/workload-identity-federation)** instead.
:::

## Endpoint URLs: Doubleword Cloud vs. Self-Hosted

All OAuth 2.0 and discovery endpoints are served from the gateway root, while inference paths differ slightly between Doubleword Cloud and a self-hosted Control Layer deployment:

| Endpoint Surface | Doubleword Cloud | Self-Hosted Control Layer |
| --- | --- | --- |
| **OAuth & Discovery Base** | `https://api.doubleword.ai` (`/oauth/*`, `/.well-known/*`) | `https://your-control-layer-instance` (`/oauth/*`, `/.well-known/*`) |
| **Browser Auth & Consent UI** | `https://app.doubleword.ai` (`/auth`, `/oauth/consent`, `/oauth/device`) | `https://your-control-layer-instance` (`/auth`, `/oauth/consent`, `/oauth/device`) |
| **Inference API Base** | `https://api.doubleword.ai/v1` | `https://your-control-layer-instance/ai/v1` |

:::note Self-Hosted Configuration
On self-hosted Control Layer deployments, OAuth 2.0 and Inference Access JWTs are disabled by default. Enable `auth.jwt.enabled` and `auth.oauth.enabled` in `config.yaml` before using these flows — see the **[Configuration Reference](/control-layer/reference/configuration#oauth-20-server-and-inference-access-jwts)**.
:::

## Quick Start with the `dw` CLI

The `dw` CLI uses OAuth 2.0 Authorization Code + S256 PKCE by default and acts as a concurrency-safe credential helper for any OpenAI- or Anthropic-compatible SDK or coding agent.

### 1. Log In

On a machine with a local browser, run:

```bash
dw login
```

Your browser opens the Doubleword consent screen (`/oauth/consent`), where you review the requested permissions and select which workspace (your personal account or an organization) to bill and scope access to.

Common login flags:

```bash
# Pre-select a specific organization workspace during browser login
dw login --org acme-corp

# Headless SSH, container, or remote devbox login (RFC 8628 Device Flow)
dw login --device

# Print the browser URL without launching a local browser automatically
dw login --no-browser

# Save credentials under a named local profile
dw login --as acme-staging
```

:::info Workspace Selection with `--device`
When logging in from a headless environment with `dw login --device`, omit `--org` — you select your personal account or target organization directly in the browser when approving the device code at `/oauth/device`.
:::

### 2. Use `dw auth token` with SDKs and Coding Agents

`dw auth token` prints a single, valid 15-minute `Bearer` JWT to `stdout` (sending any diagnostics strictly to `stderr`). Whenever the cached access token has fewer than 60 seconds remaining (configurable via `--min-ttl <seconds>`), `dw auth token` refreshes it automatically under an exclusive file lock (`~/.dw/credentials.lock`) so concurrent agent processes never race a single-use refresh token.

Pass it directly to any OpenAI-compatible SDK or CLI without writing a static secret to disk:

```bash
export OPENAI_BASE_URL="https://api.doubleword.ai/v1"
export OPENAI_API_KEY="$(dw auth token)"
```

For coding harnesses that support a dynamic credential command (such as Claude Code's `apiKeyHelper`), configure `dw auth token` directly so the agent transparently refreshes tokens across multi-hour sessions:

```json
{
  "apiKeyHelper": "dw auth token",
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.doubleword.ai"
  }
}
```

### 3. Inspect Status or Log Out

```bash
# Check active account, auth mode, billing workspace, and token expiry
dw auth status
dw whoami

# Revoke the refresh grant on the server and delete local credentials
dw logout
```

## Scopes and Least-Privilege Boundaries

Every OAuth 2.0 access token carries an explicit list of scopes enforced at the gateway edge before a request reaches any model or upstream service:

| Scope | Permitted Operations |
| --- | --- |
| `inference` | Realtime and async inference requests (`/v1/chat/completions`, `/v1/responses`, `/v1/embeddings`, and Anthropic-compatible `/v1/messages`) |
| `models:read` | List available models and read model metadata (`GET /v1/models`) |
| `batches` | Create, inspect, and cancel asynchronous batch jobs (`/v1/batches`) |
| `files` | Upload, inspect, and delete JSONL batch input/output files (`/v1/files`) |
| `profile` | Read basic identity and workspace membership metadata (`dw whoami`) |
| `offline_access` | Issue rotating 60-day refresh tokens (OAuth user grants only; never issued for OIDC workload token exchange) |

If a token lacks the scope required for an endpoint, Doubleword rejects the call immediately with `403 Forbidden` (`code: "insufficient_scope"`).

:::important Administrative Isolation
OAuth 2.0 and OIDC tokens are strictly scoped to inference, batch processing, and read-only CLI profile discovery. They **cannot** create or delete API keys, modify OIDC trust policies, manage OAuth grants, change billing settings, or manage organization members — administrative `/admin/api/v1/*` endpoints return `403 Forbidden`.
:::

## Integrating OAuth 2.0 Clients & MCP Servers

Third-party CLIs, IDE extensions, and MCP clients can integrate directly with Doubleword's OAuth 2.0 endpoints using public PKCE clients (`token_endpoint_auth_method: "none"`).

### Discovery & JWKS Metadata

Clients that support automatic OAuth/MCP discovery can query standard metadata endpoints on the gateway origin:

| Endpoint | Specification | Purpose |
| --- | --- | --- |
| `GET /.well-known/oauth-authorization-server` | RFC 8414 | Authorization, token, device, registration, revocation, and JWKS URLs plus supported scopes and grant types |
| `GET /.well-known/openid-configuration` | OIDC Discovery | Compatibility alias returning the authorization server metadata document |
| `GET /.well-known/oauth-protected-resource` | RFC 9728 | Protected resource metadata advertising the authorization server, supported scopes, and `Bearer` methods |
| `GET /.well-known/jwks.json` | RFC 7517 / FIPS 204 | Public verification keys, including post-quantum **`ML-DSA-87`** keys (`kty: "AKP"`, `alg: "ML-DSA-87"`) |

### Built-In Clients & Dynamic Client Registration (RFC 7591)

Doubleword ships built-in public client IDs for common developer tools (`dw-cli`, `claude-code`, `codex`, `opencode`, and `pi`).

MCP clients and custom coding agents can register their own public client ID on demand via `POST /oauth/register`. Registered clients must be public PKCE clients (`token_endpoint_auth_method: "none"`) and may only register loopback redirect URIs (`http://127.0.0.1:<port>/callback` or `http://localhost:<port>/callback`):

```bash
curl --fail-with-body -sS -X POST "https://api.doubleword.ai/oauth/register" \
  -H "Content-Type: application/json" \
  -d '{
    "client_name": "My MCP Client",
    "redirect_uris": ["http://127.0.0.1/callback", "http://localhost/callback"],
    "grant_types": [
      "authorization_code",
      "refresh_token",
      "urn:ietf:params:oauth:grant-type:device_code"
    ],
    "response_types": ["code"],
    "scope": "inference models:read offline_access",
    "token_endpoint_auth_method": "none"
  }'
```

The server responds with `201 Created` and a `client_id` ready for immediate use in authorization or device flows.

### Flow 1: Authorization Code with Mandatory S256 PKCE

Interactive desktop and local CLI applications should use the Authorization Code grant with **S256 PKCE** (RFC 7636). `code_challenge_method=S256` is mandatory; `plain` challenges and implicit grants are rejected.

1. **Generate a PKCE verifier and S256 challenge**: Create a cryptographically random `code_verifier` (43–128 URL-safe characters) and compute `code_challenge = BASE64URL(SHA256(code_verifier))` without padding.
2. **Start a temporary loopback listener** on `127.0.0.1` (an ephemeral port such as `http://127.0.0.1:54321/callback` is accepted for loopback clients) and open the browser to `GET /oauth/authorize`:

   ```text
   https://api.doubleword.ai/oauth/authorize?response_type=code&client_id=dw-cli&redirect_uri=http%3A%2F%2F127.0.0.1%3A54321%2Fcallback&scope=inference%20models%3Aread%20profile%20offline_access&state=<RANDOM_CSRF_STATE>&code_challenge=<S256_CHALLENGE>&code_challenge_method=S256
   ```

3. **Validate `state` and exchange the authorization code** at `POST /oauth/token` (accepts either `application/x-www-form-urlencoded` or `application/json`):

   ```bash
   curl --fail-with-body -sS -X POST "https://api.doubleword.ai/oauth/token" \
     -H "Content-Type: application/x-www-form-urlencoded" \
     --data-urlencode "grant_type=authorization_code" \
     --data-urlencode "client_id=dw-cli" \
     --data-urlencode "code=$AUTH_CODE" \
     --data-urlencode "redirect_uri=http://127.0.0.1:54321/callback" \
     --data-urlencode "code_verifier=$CODE_VERIFIER"
   ```

### Flow 2: Device Authorization Grant (RFC 8628)

For SSH sessions, devcontainers, remote servers, or headless agents where a browser cannot reach a local loopback port, use the Device Authorization Grant:

1. **Request a device and user code**:

   ```bash
   curl --fail-with-body -sS -X POST "https://api.doubleword.ai/oauth/device/code" \
     -H "Content-Type: application/x-www-form-urlencoded" \
     --data-urlencode "client_id=dw-cli" \
     --data-urlencode "scope=inference batches files models:read profile offline_access"
   ```

   Example response:

   ```json
   {
     "device_code": "dwd_...",
     "user_code": "WDJB-MJHT",
     "verification_uri": "https://app.doubleword.ai/oauth/device",
     "verification_uri_complete": "https://app.doubleword.ai/oauth/device?user_code=WDJB-MJHT",
     "expires_in": 600,
     "interval": 5
   }
   ```

2. **Prompt the user** to open `verification_uri` (or `verification_uri_complete`), confirm the displayed `user_code`, choose the billing workspace, and approve access.
3. **Poll `POST /oauth/token`** every `interval` seconds until approved:

   ```bash
   curl -sS -X POST "https://api.doubleword.ai/oauth/token" \
     -H "Content-Type: application/x-www-form-urlencoded" \
     --data-urlencode "grant_type=urn:ietf:params:oauth:grant-type:device_code" \
     --data-urlencode "client_id=dw-cli" \
     --data-urlencode "device_code=$DEVICE_CODE"
   ```

   While waiting for approval, the server returns HTTP `400` with `{"error": "authorization_pending"}`. If you receive `{"error": "slow_down"}`, increase your polling interval by 5 seconds.

## Token Lifecycle, Rotation & Revocation

### Post-Quantum `ML-DSA-87` Access Tokens

Successful `/oauth/token` responses return a short-lived `at+jwt` access token (`expires_in: 900`, or 15 minutes by default):

```json
{
  "access_token": "eyJ0eXAiOiJhdCtqd3QiLCJhbGciOiJNTC1EU0EtODci...",
  "token_type": "Bearer",
  "expires_in": 900,
  "refresh_token": "dwr_...",
  "scope": "inference models:read profile offline_access"
}
```

- **Zero-DB hot-path verification**: Access tokens are signed with post-quantum **`ML-DSA-87`** (NIST FIPS 204) and verified cryptographically in memory at the gateway edge without a database query on each inference call.
- **Drop-in compatibility**: Present the JWT in `Authorization: Bearer <access_token>` on any OpenAI-compatible endpoint (or in `x-api-key` / `Authorization: Bearer` on Anthropic `/v1/messages`).

### Refresh Token Rotation & Replay Detection

When `offline_access` is granted, `POST /oauth/token` returns an opaque `dwr_...` refresh token valid for **60 days** (configurable on self-hosted deployments via `auth.oauth.refresh_token_ttl_days`).

```bash
curl --fail-with-body -sS -X POST "https://api.doubleword.ai/oauth/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "grant_type=refresh_token" \
  --data-urlencode "client_id=dw-cli" \
  --data-urlencode "refresh_token=$REFRESH_TOKEN"
```

- **Single-use rotation**: Every refresh response issues both a fresh 15-minute `access_token` and a **new** `refresh_token`. Clients must atomically persist the new refresh token and discard the previous one.
- **Replay detection**: If an already-rotated refresh token is presented again (indicating token theft or an unsynchronized duplicate client), Doubleword immediately revokes the entire grant family and invalidates active access tokens minted from that grant.

### Revoking Access

Grants and tokens can be revoked at any time, taking effect across the gateway without waiting for the 15-minute access token TTL to elapse:

- **In the UI**: Navigate to **Auth → Connected Apps** (`/auth?tab=apps`) to view every active app, workspace attribution, granted scopes, and last-used timestamp, and click **Revoke** (organization owners and admins can also audit and revoke grants authorized against their organization).
- **From the CLI**: Run `dw logout` (or `dw logout --all`).
- **Via RFC 7009 API**: `POST /oauth/revoke` with either the `refresh_token` or an active `access_token`:

  ```bash
  curl --fail-with-body -sS -X POST "https://api.doubleword.ai/oauth/revoke" \
    -H "Content-Type: application/x-www-form-urlencoded" \
    --data-urlencode "client_id=dw-cli" \
    --data-urlencode "token=$REFRESH_OR_ACCESS_TOKEN"
  ```

## Related Guides

- **[OIDC Workload Identity Federation](/control-layer/usage/workload-identity-federation)** — Keyless RFC 8693 token exchange for GitHub Actions, Kubernetes, AWS, Google Cloud, and Vercel.
- **[Interacting via the API](/control-layer/usage/api-integration)** — OpenAI SDK configuration, model routing, and streaming examples.
- **[Configuration Reference](/control-layer/reference/configuration#oauth-20-server-and-inference-access-jwts)** — Self-hosted `auth.jwt` and `auth.oauth` settings.
