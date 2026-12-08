# Interacting via the API

The Control Layer exposes an OpenAI-compatible API (plus Anthropic `/v1/messages` compatibility) for programmatic access to AI models, allowing you to integrate inference and batch workloads using standard SDKs and developer tools.

Clicking the **API** button on any model card in the **Models** view opens interactive snippets for Python, TypeScript/Node.js, and cURL.

![OpenAI-compatible API example](/img/control-layer-api-example.png)
*Using the Control Layer with the OpenAI Python SDK — configure `base_url` and pass a short-lived token or API key*

## Authentication

All programmatic credentials are managed from the **Auth** page (`/auth`; navigating to `/api-keys` redirects automatically to `/auth`). Doubleword supports three authentication methods, all accepted identically as `Authorization: Bearer <token>` on OpenAI-compatible endpoints (and `x-api-key` or `Authorization: Bearer` on Anthropic `/v1/messages`):

| Use Case | Recommended Method | Credential Lifetime | Where to Manage |
| --- | --- | --- | --- |
| Local development, `dw` CLI, coding agents, MCP clients | **[OAuth 2.0 & CLI Login](/control-layer/usage/oauth-and-connected-apps)** | 15-minute `ML-DSA-87` JWT + rotating 60-day refresh grant | **Auth → Connected Apps** (`/auth?tab=apps`) |
| GitHub Actions, Kubernetes, AWS, GCP, Vercel, CI/CD | **[OIDC Workload Identity Federation](/control-layer/usage/workload-identity-federation)** | 15-minute `ML-DSA-87` JWT (minted per run via RFC 8693) | **Auth → Workload Identity** (`/auth?tab=oidc`) |
| Third-party SaaS platforms or legacy tools requiring a static secret | **Static API Keys** (`sk-...`) | Until revoked (optional spending caps) | **Auth → API Keys** (`/auth`) |

### 1. Short-Lived OAuth 2.0 Tokens (Recommended for Developers & Agents)

Instead of storing long-lived `sk-...` keys in shell profiles or `.env` files, authenticate once with the Doubleword CLI using OAuth 2.0 (Authorization Code + S256 PKCE, or `--device` for SSH and container sessions) and mint short-lived 15-minute bearer tokens on demand:

```bash
dw login
export OPENAI_API_KEY="$(dw auth token)"
```

Coding agents and MCP clients can also authenticate directly against Doubleword's OAuth 2.0 server via built-in client IDs or Dynamic Client Registration (`POST /oauth/register`). Active grants can be inspected and revoked with one click under **Auth → Connected Apps** (`/auth?tab=apps`).

**[Read the OAuth 2.0, CLI & Coding Agents guide →](/control-layer/usage/oauth-and-connected-apps)**

### 2. OIDC Workload Identity Federation (Recommended for CI/CD & Cloud)

Automated pipelines and cloud services can exchange their platform-issued OIDC ID token (from GitHub Actions, Kubernetes ServiceAccounts, AWS EKS, Google Cloud, Vercel, or any HTTPS OIDC issuer) directly at `POST /oauth/token` using RFC 8693 Token Exchange. Doubleword verifies the token against your trust policy and returns a scoped, short-lived access JWT — eliminating static API keys in CI secrets or cluster secret stores.

**[Read the OIDC Workload Identity Federation guide →](/control-layer/usage/workload-identity-federation)**

### 3. Static API Keys

For legacy integrations or third-party platforms that only accept a static key, generate an `sk-...` key under **Auth → API Keys** (`/auth`).

- Each key is scoped to your personal account or organization workspace and inherits your model permissions, with optional spending caps.
- Create separate keys per application or environment so you can attribute usage and rotate or revoke individual credentials without downtime.
- Treat static keys like passwords: never commit them to version control or bundle them in client-side code. If a key is exposed, revoke it immediately on the **Auth** page (`/auth`) and replace it.

## OpenAI Compatibility

The Control Layer implements the OpenAI API specification, so existing OpenAI SDKs and tools work by updating only the base URL and credential:

- **Official SDKs**: OpenAI's Python, TypeScript/Node.js, Go, and Java SDKs work out of the box (as do Anthropic SDKs targeting `/v1/messages`).
- **Developer harnesses & tools**: Coding agents (Claude Code, Codex, OpenCode, Pi) and orchestration frameworks connect directly via base URL configuration.
- **Existing applications**: Migrate from direct provider calls by updating only the endpoint URL, credential, and model name.

## Endpoint Base URLs

Use the base URL matching your deployment:

- **Doubleword Cloud**: `https://api.doubleword.ai/v1`
- **Self-Hosted Control Layer**: `https://your-control-layer-instance/ai/v1`

### Python (`openai`)

Using a short-lived token minted by `dw auth token` (recommended for local development):

```bash
dw login
export OPENAI_API_KEY="$(dw auth token)"
```

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.doubleword.ai/v1",  # Or https://your-control-layer-instance/ai/v1
    api_key=os.environ["OPENAI_API_KEY"],
)
```

### Node.js / TypeScript (`openai`)

```typescript
import OpenAI from "openai";

const openai = new OpenAI({
  baseURL: "https://api.doubleword.ai/v1", // Or https://your-control-layer-instance/ai/v1
  apiKey: process.env.OPENAI_API_KEY,
});
```

Ready-to-copy snippets pre-filled with each model's identifier are also available on the **Models** page (`/models`).

## Making Requests

Pass model identifiers (aliases) exactly as they appear in your **Models** list. The Control Layer routes each request to the configured upstream deployment transparently:

```python
response = client.chat.completions.create(
    model="Qwen/Qwen3-VL-235B-A22B-Instruct-FP8",  # Or any model available in your workspace
    messages=[{"role": "user", "content": "Hello!"}],
)
```

You only authenticate with Doubleword — upstream provider credentials are managed centrally by the Control Layer.

## Request Routing

The Control Layer routes requests based on the requested model identifier, removing the need to hardcode per-provider endpoints or distribute upstream provider keys to application teams.

If an upstream deployment is unavailable, the gateway returns a structured OpenAI-compatible JSON error response so your application can retry with backoff or fall back to an alternate model.

## Streaming Responses

Streaming responses are supported via Server-Sent Events (`stream=True`), delivering tokens incrementally as they are generated:

```python
stream = client.chat.completions.create(
    model="Qwen/Qwen3-VL-235B-A22B-Instruct-FP8",
    messages=[{"role": "user", "content": "Tell me a short story."}],
    stream=True,
)

for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
```

## Error Handling

Handle common API error conditions explicitly in production clients:

- **Authentication errors (`401 Unauthorized`)**: The access token has expired, the grant or trust policy was revoked, or the API key is invalid. For OAuth clients, refresh via `POST /oauth/token` (or re-invoke `dw auth token`); for OIDC workloads, exchange a fresh platform OIDC token.
- **Insufficient scope (`403 Forbidden`)**: OAuth and OIDC tokens enforce granular scopes (`inference`, `models:read`, `batches`, `files`). Request or allow the scope required by the target endpoint.
- **Model unavailable (`404` / `503`)**: Verify your workspace has access to the model alias and implement fallback or retry logic for transient upstream outages.
- **Rate limits (`429 Too Many Requests`)**: Honor `Retry-After` headers and retry with exponential backoff and jitter.
- **Context length exceeded (`400 Bad Request`)**: Truncate or chunk inputs that exceed the target model's context window.

## Best Practices

- **Prefer short-lived tokens over static secrets**: Use [OAuth 2.0 (`dw login`)](/control-layer/usage/oauth-and-connected-apps) on developer machines and [OIDC Workload Identity Federation](/control-layer/usage/workload-identity-federation) in CI/CD and cloud workloads so credentials expire automatically within minutes.
- **Apply least-privilege scopes**: Grant OAuth apps and OIDC trust policies only the scopes they need (for example, `inference` without `batches` or `files`).
- **Match models to the task**: Route latency-sensitive or high-volume tasks to appropriately sized models, and use `/v1/batches` for asynchronous bulk workloads.
- **Monitor usage**: Review traffic, latency, and token consumption in the Control Layer analytics views to catch anomalies early.

## Migrating from Direct Provider Access

Migrating an existing OpenAI or Anthropic integration takes four steps:

1. Authenticate via `dw login` (local), configure an [OIDC trust policy](/control-layer/usage/workload-identity-federation) (CI/cloud), or create an API key on the **Auth** page (`/auth`).
2. Point your SDK `base_url` / `baseURL` to `https://api.doubleword.ai/v1` (Doubleword Cloud) or `https://your-control-layer-instance/ai/v1` (self-hosted Control Layer).
3. Supply your Doubleword bearer token or API key in place of the upstream provider key.
4. Update model names to match the model aliases available in your workspace.
