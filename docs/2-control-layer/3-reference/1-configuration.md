---
sidebar_label: Initial Configuration
---
# Configuration Reference

The Control Layer uses a YAML configuration file to manage its core settings. The
system reads from `config.yaml` by default and supports environment
variable overrides for all settings.

## Configuration File Location

The configuration file should be named `config.yaml` and can be:

- Placed in the application root directory
- Mounted into a Docker container at `/app/config.yaml`
- Placed alongside `docker-compose.yml` (automatically mounted)

The system will read this file on startup to configure the Control Layer server and its connections.

## Environment Variable Overrides

Any configuration setting can be overridden using environment variables prefixed with
`DWCTL_`. Your custom values will be merged with the default configuration.

Nested sections can be specified by joining keys with a double underscore. For example:

- To disable native authentication: `DWCTL_AUTH__NATIVE__ENABLED=false`
- To change the port: `DWCTL_PORT=8080`
- To set the database URL: `DATABASE_URL=postgres://...` (special case, no prefix)

## Core Settings

### Server Configuration

The server configuration controls how the Clay API service binds to network
interfaces and which port it uses.

```yaml
host: "0.0.0.0"
port: 3001
```

The `host` parameter determines which network interface the server binds to.
Setting it to `0.0.0.0` makes the server accessible from any network interface.
For security reasons, you might want to restrict this to `127.0.0.1` for
local-only access or a specific IP address in production environments.

The `port` parameter specifies which TCP port the server listens on. The
default is 3001, but this can be changed to avoid conflicts with other
services.

### Database Configuration

The Control Layer requires a PostgreSQL database for persistent storage of users,
groups, models, and configuration data.

```yaml
database:
  type: external  # or 'embedded' (requires special build)
  url: "postgres://localhost:5432/control_layer"
```

The database URL follows the standard PostgreSQL connection string format. It
includes the username, hostname, port, and database name. The system expects
the database to exist and will run migrations automatically on startup.

You can also set the database URL via the `DATABASE_URL` environment variable (recommended for production):

```bash
DATABASE_URL=postgres://username@hostname:5432/database_name
```

#### Embedded Database (Advanced)

Alternatively, you can use embedded postgres (requires compiling with the
`embedded-db` feature, which is not present in the default docker image):

```yaml
database:
  type: embedded
  data_dir: "/path/to/data"  # Optional: directory for database storage
  persistent: false  # Set to true to persist data between restarts
```

### Admin User

The system requires an initial admin user for bootstrapping access control.
This user is created automatically on first startup if it doesn't already
exist.

```yaml
admin_email: "test@doubleword.ai"
admin_password: "hunter2"
```

:::danger
Change the default admin password immediately in production!
:::

This email address becomes the primary administrator account. Additional admin
users must be created through the web interface after signing in with this
initial account.

### Secret Key

A secret key is required for JWT signing when native authentication is enabled.

```yaml
secret_key: "your-secret-key-here"
```

This can also be set via the `SECRET_KEY` environment variable. Generate a secure random key using:

```bash
openssl rand -base64 32
```

## Authentication Configuration

The Control Layer supports multiple authentication methods that can be configured independently.

### Native Authentication

Native username/password authentication stores users in the local database and allows them to login at `http://<host>:<port>/login`.

```yaml
auth:
  native:
    enabled: true  # Enable native login system
    allow_registration: false  # Whether users can sign up themselves
    password:
      min_length: 8
      max_length: 64
    session:
      timeout: "24h"
      cookie_name: "dwctl_session"
      cookie_secure: true
      cookie_same_site: "strict"
```

When `allow_registration` is `false` (recommended for security), admins must create new users via the interface or API.

### Proxy Header Authentication

Accepts and auto-creates users based on email addresses supplied in a configurable header. This lets you use an upstream proxy (like an identity-aware proxy) to authenticate users.

```yaml
auth:
  proxy_header:
    enabled: false
    header_name: "x-doubleword-user"
    groups_field_name: "x-doubleword-user-groups"
    blacklisted_sso_groups:
      - "t1"
      - "t2"
    provider_field_name: "x-doubleword-sso-provider"
    import_idp_groups: false
    auto_create_users: true
```

When `auto_create_users` is `false`, users must be pre-created by an admin. Users that aren't pre-created will receive a 403 Forbidden error.

### Security Settings

Controls session expiry and CORS settings.

```yaml
auth:
  security:
    jwt_expiry: "24h"  # How long session cookies are valid
    cors:
      allowed_origins:
        - "http://localhost:3001"
      allow_credentials: true
      max_age: 3600  # Cache preflight requests for 1 hour
```

:::warning
In production, make sure your frontend URL is listed in `allowed_origins`.
:::

### OAuth 2.0 Server and Inference Access JWTs {#oauth-20-server-and-inference-access-jwts}

Controls stateless post-quantum Inference Access JWTs (`auth.jwt`), the public-client OAuth 2.0 authorization server (`auth.oauth`), and RFC 8693 OIDC Workload Identity Federation (`auth.oauth.workload_federation_enabled`). Both subsystems default to `false` so self-hosted deployments only expose `/oauth/*` and JWKS signing keys when explicitly enabled.

For client integration details, see **[OAuth 2.0, CLI & Coding Agents](/control-layer/usage/oauth-and-connected-apps)** and **[OIDC Workload Identity Federation](/control-layer/usage/workload-identity-federation)**.

```yaml
auth:
  jwt:
    enabled: false  # DWCTL_AUTH__JWT__ENABLED
    # issuer: "https://control-layer.example.com"  # Defaults to dashboard_url without trailing slash
    audience: "doubleword-inference"
    default_ttl_seconds: 900  # Access token TTL in seconds (clamped to 60..=3600)
    default_algorithm: "ML-DSA-87"  # "ML-DSA-87" (default), "ML-DSA-65", or "ES384"
    # Dedicated >= 32-byte root secret for HKDF-SHA384 key derivation (48+ random bytes recommended).
    # Supply via DWCTL_AUTH__JWT__SIGNING_SECRET or secrets_file; never falls back to secret_key.
    # signing_secret: "..."
    signing_keys: []  # Optional explicit asymmetric keys; first entry signs, all published in JWKS

  oauth:
    enabled: false  # DWCTL_AUTH__OAUTH__ENABLED (requires auth.jwt.enabled: true)
    workload_federation_enabled: false  # DWCTL_AUTH__OAUTH__WORKLOAD_FEDERATION_ENABLED
    allowed_external_oidc_algorithms:
      - "RS256"
      - "RS384"
      - "RS512"
      - "PS256"
      - "PS384"
      - "PS512"
      - "ES384"
    auth_code_ttl_seconds: 300      # PKCE authorization code lifetime (5 minutes)
    device_code_ttl_seconds: 600    # RFC 8628 device code lifetime (10 minutes)
    refresh_token_ttl_days: 60      # Rotating refresh grant lifetime (60 days)
    trusted_proxy_hops: 0           # Trusted X-Forwarded-For hops skipped for per-IP rate limiting
    register_rate_limit_per_minute: 20
    register_rate_limit_burst: 10
    token_rate_limit_per_minute: 120
    token_rate_limit_burst: 30
```

#### `auth.jwt` Settings

- **`enabled`** (`DWCTL_AUTH__JWT__ENABLED`, default `false`): Enables `at+jwt` bearer token verification on `/ai/v1/*` and publishes public verification keys at `GET /.well-known/jwks.json`.
- **`signing_secret`** (`DWCTL_AUTH__JWT__SIGNING_SECRET`): Dedicated high-entropy root secret (minimum 32 bytes; 48+ random bytes recommended) used to derive deterministic asymmetric signing keys via HKDF-SHA384 when `signing_keys` is empty. Must be distinct from `secret_key` — the server never falls back to `secret_key`. Generate a suitable value with:

  ```bash
  openssl rand -base64 48
  ```

- **`default_algorithm`** (`DWCTL_AUTH__JWT__DEFAULT_ALGORITHM`, default `"ML-DSA-87"`): Asymmetric JOSE algorithm used for derived keys — post-quantum NIST FIPS 204 `"ML-DSA-87"` (default), `"ML-DSA-65"`, or `"ES384"`.
- **`issuer`** (optional): Expected `iss` claim on minted and verified JWTs. Defaults to `dashboard_url` normalized without a trailing slash.
- **`audience`** (default `"doubleword-inference"`): Expected `aud` claim on Doubleword Inference Access JWTs.
- **`default_ttl_seconds`** (default `900`): Default access token lifetime in seconds (clamped to `60`–`3600`).
- **`signing_keys`** (default `[]`): Optional explicit list of asymmetric signing keys for manual key rotation. The first entry signs new tokens while all entries remain published in `/.well-known/jwks.json` and accepted for verification.

#### `auth.oauth` Settings

- **`enabled`** (`DWCTL_AUTH__OAUTH__ENABLED`, default `false`): Enables `/oauth/*` (`authorize`, `device/code`, `register`, `token`, `revoke`), `/.well-known/oauth-authorization-server`, `/.well-known/openid-configuration`, `/.well-known/oauth-protected-resource`, and Connected Apps grant management. Requires `auth.jwt.enabled: true`.
- **`workload_federation_enabled`** (`DWCTL_AUTH__OAUTH__WORKLOAD_FEDERATION_ENABLED`, default `false`): Independent opt-in and kill-switch for OIDC Workload Identity Federation (`/admin/api/v1/*/oidc-policies` and RFC 8693 `token-exchange`). Setting this back to `false` immediately disables token exchange and rejects any in-flight workload JWTs.
- **`allowed_external_oidc_algorithms`**: Asymmetric algorithms accepted on external OIDC `subject_token` JWTs (`RS256`, `RS384`, `RS512`, `PS256`, `PS384`, `PS512`, `ES384` by default). Add `"ES256"` or `"EdDSA"` explicitly if required by a custom OIDC issuer; `"none"` and symmetric `"HS*"` algorithms are always rejected.
- **`auth_code_ttl_seconds`** (default `300`), **`device_code_ttl_seconds`** (default `600`), and **`refresh_token_ttl_days`** (default `60`): Lifetimes for PKCE authorization codes, RFC 8628 device codes, and rotating `offline_access` refresh grants.
- **`trusted_proxy_hops`** (default `0`): Number of trusted reverse-proxy hops from the right of `X-Forwarded-For` to skip when extracting the client IP for `/oauth/*` rate limiting. Keep at `0` unless every incoming request traverses a known, fixed number of trusted proxies.
- **`register_rate_limit_per_minute`** / **`register_rate_limit_burst`** (defaults `20` / `10`) and **`token_rate_limit_per_minute`** / **`token_rate_limit_burst`** (defaults `120` / `30`): Per-client-IP rate limits protecting public OAuth endpoints.

## Model Sources

Model sources define the AI inference endpoints that the Control Layer can
connect to. These are configured as a list of sources, each with its own
connection parameters.

```yaml
model_sources: []
```

Each model source requires several parameters:

```yaml
model_sources:
  - name: "openai"
    url: "https://api.openai.com"
    api_key: "sk-..."
    sync_interval: "30s"
```

The `name` field provides a unique identifier for the model source. This name
is used internally to track models and their origins.

The `url` field specifies the base URL of the inference endpoint. This should
be the root URL without any path components.

The `api_key` field contains the authentication token for the model source.
This is required for commercial APIs like OpenAI and Anthropic. For internal
services, this field may be omitted if no authentication is required.

The `sync_interval` field determines how often the system queries the model
source for available models. This accepts duration strings like "30s", "1m", or
"5m". Shorter intervals provide more up-to-date model lists but increase API
usage.

### Supported Model Sources

The Control Layer supports any OpenAI-compatible model provider.
For the purposes of setting up model sources in configuration, this means:

1. The provider must have a `v1/models` endpoint that returns a list of
   available models.

### Model Source Persistence

Model sources are only seeded from the configuration file on the very first run
when the database is empty. After initial setup, model sources are managed
dynamically through the API. Changes to the `model_sources` configuration
after initial setup will not be reflected in a running system with a 'seeded'
database.

## Frontend Metadata

The metadata section configures display information shown in the web interface header.

```yaml
metadata:
  region: "UK South"
  organization: "ACME Corp"
```

The `region` field displays the deployment region or data center location. This
helps users understand where their requests are being processed.

The `organization` field shows the name of the organization running this
Control Layer instance. This provides context in multi-tenant or multi-region
deployments.

## Request Logging

By default, the Control Layer logs all requests and responses to the database asynchronously, with minimal performance impact.

```yaml
enable_request_logging: true
```

If you have sensitive data in your requests/responses, you can disable logging by setting this to `false`.

## Complete Default Configuration

Here's the complete default configuration with all available options:

```yaml
# Secret key for JWT signing (required in production when native auth is enabled)
# secret_key: null  # Must be provided via env var or config

# Admin user - created on first startup
admin_email: "test@doubleword.ai"
admin_password: "hunter2"  # TODO: Change in production!

# Authentication configuration
auth:
  native:
    enabled: true
    allow_registration: false
    password:
      min_length: 8
      max_length: 64
    session:
      timeout: "24h"
      cookie_name: "dwctl_session"
      cookie_secure: true
      cookie_same_site: "strict"

  proxy_header:
    enabled: false
    header_name: "x-doubleword-user"
    groups_field_name: "x-doubleword-user-groups"
    blacklisted_sso_groups:
      - "t1"
      - "t2"
    provider_field_name: "x-doubleword-sso-provider"
    import_idp_groups: false
    auto_create_users: true

  security:
    jwt_expiry: "24h"
    cors:
      allowed_origins:
        - "http://localhost:3001"
      allow_credentials: true
      max_age: 3600

  jwt:
    enabled: false
    audience: "doubleword-inference"
    default_ttl_seconds: 900
    default_algorithm: "ML-DSA-87"
    # signing_secret: null  # Dedicated >= 32-byte secret required when jwt.enabled is true
    signing_keys: []

  oauth:
    enabled: false
    workload_federation_enabled: false
    allowed_external_oidc_algorithms:
      - "RS256"
      - "RS384"
      - "RS512"
      - "PS256"
      - "PS384"
      - "PS512"
      - "ES384"
    auth_code_ttl_seconds: 300
    device_code_ttl_seconds: 600
    refresh_token_ttl_days: 60
    trusted_proxy_hops: 0
    register_rate_limit_per_minute: 20
    register_rate_limit_burst: 10
    token_rate_limit_per_minute: 120
    token_rate_limit_burst: 30

# Model sources seeded on first boot
model_sources: []
# Example:
# model_sources:
#   - name: "openai"
#     url: "https://api.openai.com"
#     api_key: "sk-..."

# Frontend metadata
metadata:
  region: "UK South"
  organization: "ACME Corp"

# Server configuration
host: "0.0.0.0"
port: 3001

# Database configuration
database:
  type: external
  url: "postgres://localhost:5432/control_layer"

# Request logging
enable_request_logging: true
```

## Configuration Validation

The system validates configuration on startup and will fail to start if
required settings are missing or invalid. Required settings include:

- A valid database URL that can be connected to
- An admin email address in valid email format
- A host and port that can be bound to
- When `auth.jwt.enabled` is `true`, a dedicated `auth.jwt.signing_secret` of at least 32 bytes (or non-empty `auth.jwt.signing_keys`)
- When `auth.oauth.enabled` is `true`, `auth.jwt.enabled` must also be `true`

Model sources are validated when they're used, not at startup. Invalid model
sources will log errors but won't prevent the system from starting.
