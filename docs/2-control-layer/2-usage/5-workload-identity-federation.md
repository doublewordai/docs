---
sidebar_label: Workload Identity Federation
title: OIDC Workload Identity Federation
---

# OIDC Workload Identity Federation

OIDC Workload Identity Federation lets CI/CD pipelines, Kubernetes pods, and cloud services authenticate with Doubleword **without storing static API keys**. Workloads present a short-lived OpenID Connect (OIDC) JWT issued natively by their runtime platform and exchange it at `POST /oauth/token` (RFC 8693 Token Exchange) for a scoped, 15-minute Doubleword access token.

:::tip Interactive CLI or Coding Agent?
Workload Identity Federation is built for automated, non-interactive workloads. For developer laptops, SSH sessions, and coding agents, use **[OAuth 2.0, CLI & Coding Agents](/control-layer/usage/oauth-and-connected-apps)** (`dw login` and `dw auth token`).
:::

## How It Works

1. **Create a trust policy** under **Auth → Workload Identity** (`/auth?tab=oidc`) specifying which external OIDC issuer, audience, subject pattern, and JWT claims are trusted for your organization or personal account, along with the scopes and maximum TTL to grant.
2. **Mint a platform OIDC token**: At runtime, your workload requests an OIDC ID token from its platform (for example, GitHub Actions, a Kubernetes projected ServiceAccount volume, Google Cloud, AWS EKS, or Vercel) with `aud` matching your policy's **Audience**.
3. **Exchange via RFC 8693**: The workload sends the OIDC token to `POST /oauth/token` with `grant_type=urn:ietf:params:oauth:grant-type:token-exchange` and your `organization_id`.
4. **Call Doubleword APIs**: Doubleword verifies the external token against the issuer's published JWKS, evaluates your trust policies, and returns a short-lived post-quantum **`ML-DSA-87`** `Bearer` JWT accepted by all permitted inference and batch endpoints. No refresh token is ever issued — when an access token nears expiry, the workload simply exchanges a fresh platform OIDC token.

## Endpoint URLs: Doubleword Cloud vs. Self-Hosted

| Endpoint Surface | Doubleword Cloud | Self-Hosted Control Layer |
| --- | --- | --- |
| **Token Exchange Endpoint** | `https://api.doubleword.ai/oauth/token` | `https://your-control-layer-instance/oauth/token` |
| **Recommended OIDC Audience** | `https://api.doubleword.ai/v1` | `https://your-control-layer-instance/ai/v1` |
| **Inference API Base** | `https://api.doubleword.ai/v1` | `https://your-control-layer-instance/ai/v1` |
| **Trust Policy UI** | `https://app.doubleword.ai/auth?tab=oidc` | `https://your-control-layer-instance/auth?tab=oidc` |

:::note Self-Hosted Configuration
On self-hosted Control Layer deployments, enable `auth.jwt.enabled`, `auth.oauth.enabled`, and `auth.oauth.workload_federation_enabled` in `config.yaml` — see the **[Configuration Reference](/control-layer/reference/configuration#oauth-20-server-and-inference-access-jwts)**.
:::

## Configuring a Trust Policy

### Creating a Policy in the UI

1. Open **Auth → Workload Identity** (`/auth?tab=oidc`). Organization policies are managed by organization **Owners** and **Admins**; personal account policies can be created when viewing your personal workspace.
2. Click **Create policy** (or **Add policy**) and select a provider preset (**GitHub Actions**, **Vercel**, **AWS / EKS**, **Google Cloud**, or **Custom JWKS**).
3. Configure the trust rules:

| Field | API Key | Description |
| --- | --- | --- |
| **Name** | `name` | Human-readable label for auditing (for example, `GitHub Actions Eval Pipeline`). |
| **Issuer URL** | `issuer` | HTTPS URL of the OIDC identity provider (for example, `https://token.actions.githubusercontent.com`). Doubleword discovers signing keys automatically via `{issuer}/.well-known/openid-configuration` unless an explicit HTTPS `jwks_uri` is provided. |
| **Audience** | `audience` | Expected `aud` claim on the external OIDC token (defaults to `https://api.doubleword.ai/v1` on Doubleword Cloud). Your workload **must** mint its OIDC token with this exact audience. |
| **Subject pattern** | `subject_pattern` | Exact `sub` claim match or `*` glob wildcard (up to 512 characters), such as `repo:acme-corp/ai-service:ref:refs/heads/main` or `repo:acme-corp/ai-service:environment:production`. A bare `*` requires at least one extra claim condition. |
| **Extra claim conditions** | `extra_claim_conditions` | Exact string key-value matches against verified JWT claims (for example, `repository_owner=acme-corp` or `job_workflow_ref=acme-corp/ai-service/.github/workflows/deploy.yml@refs/heads/main`). |
| **Allowed scopes** | `allowed_scopes` | Subset of `inference`, `models:read`, `batches`, and `files` (defaults to `inference` and `models:read`). |
| **Max token TTL** | `max_ttl_seconds` | Lifetime in seconds for minted Doubleword access JWTs (`60`–`3600`, `300`–`3600` recommended in production; defaults to `900` seconds / 15 minutes). |

Once created, expand the policy card on `/auth?tab=oidc` to view ready-to-copy snippets pre-populated with your exact `organization_id`, `audience`, and `scope`.

### Tenant-Pinning Rules on Shared Issuers

Public CI and cloud issuers sign tokens for every customer from a single `issuer` URL. To prevent cross-tenant impersonation from overly broad wildcards, Doubleword enforces tenant boundary checks when saving a policy:

- **GitHub Actions (`https://token.actions.githubusercontent.com`)**: Every policy must pin your GitHub organization or user either via a non-wildcard `repository_owner` entry in `extra_claim_conditions` (for example, `{"repository_owner": "acme-corp"}`) or via a non-wildcard `repo:<owner>/...` prefix in `subject_pattern` (for example, `repo:acme-corp/ai-service:*`).
- **Google Cloud (`https://accounts.google.com`)**: Any policy that uses a `*` wildcard in `subject_pattern` must pin a non-wildcard `google.organization_id` or `hd` claim in `extra_claim_conditions`.

### Common Provider Claim Patterns

| Platform | Issuer URL (`issuer`) | Example `subject_pattern` | Recommended `extra_claim_conditions` |
| --- | --- | --- | --- |
| **GitHub Actions** | `https://token.actions.githubusercontent.com` | `repo:acme-corp/ai-service:ref:refs/heads/main` or `repo:acme-corp/ai-service:environment:production` | `{"repository_owner": "acme-corp"}` |
| **Kubernetes / AWS EKS** | `https://oidc.eks.<region>.amazonaws.com/id/<cluster_id>` (or cluster OIDC issuer) | `system:serviceaccount:ai-prod:inference-worker` | Namespace or service-account claims if custom projected claims are enabled |
| **Google Cloud** | `https://accounts.google.com` | `<SERVICE_ACCOUNT_UNIQUE_NUMERIC_ID>` | `{"google.organization_id": "<ORG_ID>"}` or `{"hd": "acme-corp.com"}` |
| **Vercel** | `https://oidc.vercel.com/<team-slug>` (or `https://oidc.vercel.com`) | `owner:acme-corp:project:ai-web:environment:production` | `{"owner": "acme-corp", "environment": "production"}` |

### Managing Trust Policies via the Admin API

Authenticated session users or platform management scripts can also manage OIDC trust policies over REST:

- **Organization policies** (organization owner or admin):
  - `GET /admin/api/v1/organizations/{org_id}/oidc-policies`
  - `POST /admin/api/v1/organizations/{org_id}/oidc-policies`
  - `PATCH /admin/api/v1/organizations/{org_id}/oidc-policies/{policy_id}`
  - `DELETE /admin/api/v1/organizations/{org_id}/oidc-policies/{policy_id}`
- **Personal account policies**:
  - `GET /admin/api/v1/users/current/oidc-policies`
  - `POST /admin/api/v1/users/current/oidc-policies`
  - `PATCH /admin/api/v1/users/current/oidc-policies/{policy_id}`
  - `DELETE /admin/api/v1/users/current/oidc-policies/{policy_id}`

Example `POST` payload:

```json
{
  "name": "GitHub Actions Main Branch",
  "provider_preset": "github_actions",
  "issuer": "https://token.actions.githubusercontent.com",
  "audience": "https://api.doubleword.ai/v1",
  "subject_pattern": "repo:acme-corp/ai-service:ref:refs/heads/main",
  "extra_claim_conditions": {
    "repository_owner": "acme-corp"
  },
  "allowed_scopes": ["inference", "models:read"],
  "max_ttl_seconds": 900
}
```

## RFC 8693 Token Exchange Reference

Workloads exchange their external OIDC JWT by sending an HTTP `POST` request (either `application/x-www-form-urlencoded` or `application/json`) to `/oauth/token`:

| Parameter | Required | Value |
| --- | --- | --- |
| `grant_type` | Yes | `urn:ietf:params:oauth:grant-type:token-exchange` |
| `subject_token` | Yes | Raw OIDC JWT signed by the external identity provider |
| `subject_token_type` | Yes | `urn:ietf:params:oauth:token-type:jwt` (`urn:ietf:params:oauth:token-type:id_token` is also accepted) |
| `organization_id` | Yes | UUID of the Doubleword organization (or personal user account) whose trust policies to evaluate and bill (`org_id` is also accepted) |
| `scope` | No | Space-delimited subset of the matching policy's `allowed_scopes` (for example, `inference models:read`). Defaults to all scopes allowed by the matched policy |

Successful responses return HTTP `200 OK` (`Cache-Control: no-store`):

```json
{
  "access_token": "eyJ0eXAiOiJhdCtqd3QiLCJhbGciOiJNTC1EU0EtODci...",
  "issued_token_type": "urn:ietf:params:oauth:token-type:access_token",
  "token_type": "Bearer",
  "expires_in": 900,
  "scope": "inference models:read"
}
```

## Integration Examples

:::info Adjusting URLs for Self-Hosted Control Layer
The examples below target **Doubleword Cloud** (`https://api.doubleword.ai/oauth/token` and `https://api.doubleword.ai/v1`). For a **self-hosted Control Layer** instance, replace the token endpoint with `https://your-control-layer-instance/oauth/token` and the inference base URL (and audience) with `https://your-control-layer-instance/ai/v1`.
:::

### GitHub Actions Workflow

Grant the job `id-token: write` permission, mint an OIDC token with `audience=https://api.doubleword.ai/v1`, mask the resulting Doubleword access token in runner logs with `::add-mask::`, and call `/v1/chat/completions`:

```yaml
name: Doubleword Keyless Inference

on:
  push:
    branches: [main]

jobs:
  evaluate:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    env:
      DOUBLEWORD_ORG_ID: "00000000-0000-0000-0000-000000000000" # Replace with your organization or account UUID
    steps:
      - uses: actions/checkout@v4

      - name: Exchange GitHub OIDC token for Doubleword access token
        run: |
          OIDC_TOKEN="$(curl --fail-with-body -sS \
            -H "Authorization: Bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
            "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=https%3A%2F%2Fapi.doubleword.ai%2Fv1" \
            | jq -r .value)"

          ACCESS_TOKEN="$(curl --fail-with-body -sS \
            -X POST "https://api.doubleword.ai/oauth/token" \
            -H "Content-Type: application/x-www-form-urlencoded" \
            --data-urlencode "grant_type=urn:ietf:params:oauth:grant-type:token-exchange" \
            --data-urlencode "subject_token_type=urn:ietf:params:oauth:token-type:jwt" \
            --data-urlencode "subject_token=$OIDC_TOKEN" \
            --data-urlencode "organization_id=$DOUBLEWORD_ORG_ID" \
            --data-urlencode "scope=inference models:read" \
            | jq -r .access_token)"

          echo "::add-mask::$ACCESS_TOKEN"
          echo "OPENAI_API_KEY=$ACCESS_TOKEN" >> "$GITHUB_ENV"
          echo "OPENAI_BASE_URL=https://api.doubleword.ai/v1" >> "$GITHUB_ENV"

      - name: Run chat completion
        run: |
          curl --fail-with-body -sS "https://api.doubleword.ai/v1/chat/completions" \
            -H "Authorization: Bearer $OPENAI_API_KEY" \
            -H "Content-Type: application/json" \
            -d '{
              "model": "Qwen/Qwen3-VL-235B-A22B-Instruct-FP8",
              "messages": [{"role": "user", "content": "Summarize why keyless OIDC authentication improves CI security in two sentences."}]
            }' | jq -r '.choices[0].message.content'
```

### Kubernetes Projected ServiceAccount Token

Mount a projected `serviceAccountToken` volume with `audience: https://api.doubleword.ai/v1` into your pod. Kubernetes automatically refreshes the projected token file before expiry:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: inference-worker
  namespace: ai-prod
spec:
  serviceAccountName: inference-worker
  containers:
    - name: app
      image: ghcr.io/acme-corp/inference-worker:latest
      env:
        - name: OIDC_TOKEN_FILE
          value: /var/run/secrets/doubleword/token
        - name: DOUBLEWORD_ORG_ID
          value: "00000000-0000-0000-0000-000000000000"
      volumeMounts:
        - name: doubleword-oidc
          mountPath: /var/run/secrets/doubleword
          readOnly: true
  volumes:
    - name: doubleword-oidc
      projected:
        sources:
          - serviceAccountToken:
              path: token
              audience: https://api.doubleword.ai/v1
              expirationSeconds: 3600
```

Configure the matching trust policy with your cluster's OIDC `issuer` URL, `audience` set to `https://api.doubleword.ai/v1`, and `subject_pattern` set to `system:serviceaccount:ai-prod:inference-worker`.

### TypeScript (OpenAI SDK)

```typescript
import OpenAI from "openai";

async function createDoublewordClient(
  oidcToken: string,
  organizationId: string,
): Promise<OpenAI> {
  const response = await fetch("https://api.doubleword.ai/oauth/token", {
    method: "POST",
    headers: { "Content-Type": "application/x-www-form-urlencoded" },
    body: new URLSearchParams({
      grant_type: "urn:ietf:params:oauth:grant-type:token-exchange",
      subject_token_type: "urn:ietf:params:oauth:token-type:jwt",
      subject_token: oidcToken,
      organization_id: organizationId,
      scope: "inference models:read",
    }),
  });

  if (!response.ok) {
    throw new Error(`OIDC token exchange failed: ${await response.text()}`);
  }

  const { access_token } = (await response.json()) as { access_token: string };

  return new OpenAI({
    apiKey: access_token,
    baseURL: "https://api.doubleword.ai/v1",
  });
}

const client = await createDoublewordClient(
  process.env.OIDC_TOKEN!,
  process.env.DOUBLEWORD_ORG_ID!,
);

const completion = await client.chat.completions.create({
  model: "Qwen/Qwen3-VL-235B-A22B-Instruct-FP8",
  messages: [{ role: "user", content: "Hello from an OIDC workload!" }],
});
console.log(completion.choices[0]?.message.content);
```

### Python (`requests` + `openai`)

```python
import os
import requests
from openai import OpenAI


def create_doubleword_client(oidc_token: str, organization_id: str) -> OpenAI:
    response = requests.post(
        "https://api.doubleword.ai/oauth/token",
        data={
            "grant_type": "urn:ietf:params:oauth:grant-type:token-exchange",
            "subject_token_type": "urn:ietf:params:oauth:token-type:jwt",
            "subject_token": oidc_token,
            "organization_id": organization_id,
            "scope": "inference models:read",
        },
        timeout=30,
    )
    response.raise_for_status()
    access_token = response.json()["access_token"]

    return OpenAI(
        api_key=access_token,
        base_url="https://api.doubleword.ai/v1",
    )


client = create_doubleword_client(
    oidc_token=os.environ["OIDC_TOKEN"],
    organization_id=os.environ["DOUBLEWORD_ORG_ID"],
)

completion = client.chat.completions.create(
    model="Qwen/Qwen3-VL-235B-A22B-Instruct-FP8",
    messages=[{"role": "user", "content": "Hello from Python with zero static keys!"}],
)
print(completion.choices[0].message.content)
```

### cURL

```bash
# 1. Exchange external OIDC_TOKEN for a 15-minute Doubleword access JWT
ACCESS_TOKEN="$(curl --fail-with-body -sS \
  -X POST "https://api.doubleword.ai/oauth/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "grant_type=urn:ietf:params:oauth:grant-type:token-exchange" \
  --data-urlencode "subject_token_type=urn:ietf:params:oauth:token-type:jwt" \
  --data-urlencode "subject_token=$OIDC_TOKEN" \
  --data-urlencode "organization_id=$DOUBLEWORD_ORG_ID" \
  --data-urlencode "scope=inference models:read" \
  | jq -r .access_token)"

# 2. Call Doubleword inference API (use /ai/v1/chat/completions on self-hosted Control Layer)
curl --fail-with-body -sS "https://api.doubleword.ai/v1/chat/completions" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen/Qwen3-VL-235B-A22B-Instruct-FP8",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

## Disabling Policies & Emergency Revocation

Each trust policy card under **Auth → Workload Identity** (`/auth?tab=oidc`) includes an **Enabled** toggle as well as a **Delete policy** action:

- **Toggling a policy off (`enabled: false`) or deleting it** takes effect immediately: new `/oauth/token` exchanges against that policy are rejected, **and** any already-issued access tokens minted under that policy ID are revoked across the gateway without waiting for their TTL to expire.
- For self-hosted operators, setting `auth.oauth.workload_federation_enabled: false` acts as a global kill-switch that blocks all OIDC policy management, blocks RFC 8693 token exchanges, and rejects any in-flight workload JWTs immediately.

## Troubleshooting

| Symptom / Error | Cause & Fix |
| --- | --- |
| `400 Bad Request` (`invalid_grant`: audience / policy mismatch) | Inspect the workload's decoded OIDC JWT payload and verify that `iss` (without trailing slash), `aud`, `sub`, and every key in `extra_claim_conditions` match an **enabled** policy belonging to `organization_id`. |
| `400 Bad Request` (`invalid_request`: missing `organization_id`) | RFC 8693 workload token exchanges require `organization_id` (your organization UUID, or your personal user UUID for personal trust policies). Copy the pre-filled UUID from the policy snippet on `/auth?tab=oidc`. |
| `400 Bad Request` (`invalid_scope`) | One or more requested scopes are not permitted by the matched trust policy's `allowed_scopes` (or include user-only scopes such as `offline_access` or `profile`). |
| `400 Bad Request` (`invalid_grant`: unsupported signing algorithm) | By default, Doubleword accepts asymmetric `RS256`, `RS384`, `RS512`, `PS256`, `PS384`, `PS512`, and `ES384` signatures on external OIDC tokens. If a custom issuer signs with `ES256` or `EdDSA`, self-hosted administrators can opt in via `auth.oauth.allowed_external_oidc_algorithms` in [`config.yaml`](/control-layer/reference/configuration#oauth-20-server-and-inference-access-jwts). |
| `403 Forbidden` on `/admin/api/v1/*` | Workload tokens are restricted strictly to `/v1/*` (or `/ai/v1/*` on self-hosted instances) inference, models, files, and batch routes. They cannot call administrative endpoints. |

## Related Guides

- **[OAuth 2.0, CLI & Coding Agents](/control-layer/usage/oauth-and-connected-apps)** — Interactive browser PKCE login, device flow, and `dw auth token` for developer tools.
- **[Interacting via the API](/control-layer/usage/api-integration)** — Overview of all authentication methods and OpenAI SDK usage.
- **[Configuration Reference](/control-layer/reference/configuration#oauth-20-server-and-inference-access-jwts)** — Self-hosted `auth.jwt` and `auth.oauth` settings.
