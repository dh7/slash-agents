# Agents Endpoint Specification v0.1 (Draft)

## 1. Purpose

This specification defines a simple convention for API providers to publish agent-usable operational metadata at a predictable path.

## 2. Discovery

### 2.1 Canonical path

For an API base URL, providers SHOULD expose:

- `GET /agents`

Example:

- Base URL: `https://api.example.com`
- Discovery URL: `https://api.example.com/agents`

### 2.2 Optional compatibility paths

Providers MAY additionally expose:

- `/.well-known/agents`
- `/.well-known/agent-api`

If exposed, they SHOULD return the same payload as `/agents` or a redirect to `/agents`.

## 3. Media type

For v0.1, responses MUST be JSON with `Content-Type: application/json`.

## 4. Required fields

- `spec_version` (string): version of this convention, e.g. `"0.1"`
- `api_name` (string)
- `base_urls` (object): at least `production`; optional `sandbox`
- `auth` (object): auth schemes and token details
- `versioning` (object): strategy and supported/default versions
- `rate_limits` (object): limits and relevant headers
- `retries` (object): retryable conditions and backoff hints
- `idempotency` (object): support and header semantics
- `pagination` (object): cursor/offset contract
- `error_model` (object): machine-parseable errors
- `specs` (array): OpenAPI and related docs links

## 5. Optional fields

- `health` (object): health/status endpoint(s)
- `deprecations` (array): sunset dates and migration links
- `webhooks` (object): delivery/signature/retry model
- `support` (object): support and incident URLs

## 6. Minimal example

```json
{
  "spec_version": "0.1",
  "api_name": "Example Payments API",
  "base_urls": {
    "production": "https://api.example.com",
    "sandbox": "https://sandbox-api.example.com"
  },
  "auth": {
    "schemes": ["oauth2_client_credentials"],
    "token_url": "https://auth.example.com/oauth/token",
    "scopes": ["payments:read", "payments:write"]
  },
  "versioning": {
    "strategy": "header",
    "header": "X-API-Version",
    "supported": ["2026-01-01", "2025-11-01"],
    "default": "2026-01-01"
  },
  "rate_limits": {
    "global_rps": 20,
    "burst": 40,
    "headers": {
      "remaining": "X-RateLimit-Remaining",
      "reset": "X-RateLimit-Reset"
    }
  },
  "retries": {
    "retryable_http_statuses": [408, 425, 429, 500, 502, 503, 504],
    "backoff": "exponential_jitter"
  },
  "idempotency": {
    "supported": true,
    "header": "Idempotency-Key",
    "ttl_hours": 24
  },
  "pagination": {
    "type": "cursor",
    "cursor_param": "cursor",
    "limit_param": "limit",
    "max_limit": 100
  },
  "error_model": {
    "format": "application/problem+json",
    "retryable_codes": ["rate_limit", "timeout", "upstream_unavailable"]
  },
  "specs": [
    {
      "type": "openapi",
      "url": "https://api.example.com/openapi.json"
    },
    {
      "type": "human_docs",
      "url": "https://developer.example.com/docs"
    }
  ],
  "health": {
    "status_url": "https://status.example.com/api/summary"
  }
}
```

## 7. Non-goals

- Replacing OpenAPI
- Repeating complete endpoint request/response schemas
- Defining business-domain behavior for each endpoint

## 8. Security considerations

- Do not include secrets in `/agents`.
- Keep sensitive internal topology out of public profiles.
- If needed, serve a reduced public profile and a richer authenticated profile.
