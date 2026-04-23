# SlashAgents

A simple convention: every API can publish a runtime guide at `GET /agents`.

## Goal

Given only an API base URL, an AI agent should fetch one URL and learn how to safely operate the API in production.

## Canonical route and format

- `GET /agents` (canonical)
- Response should be plain text (`text/plain`)

## Optional compatibility routes

- `GET /.well-known/agents`
- `GET /.well-known/agent-api`

If exposed, they SHOULD return the same content as `/agents` (or redirect to it).

## Why this is complementary to existing standards

SlashAgents does not replace OpenAPI or docs pages.

- `/openapi.json`: endpoint shape and schema
- `/docs`: human browsing and exploration
- `/agents`: plain-text runtime operating guide for autonomous agents

The `/agents` guide covers what OpenAPI often does not express clearly:

- Live state/status pointers
- Concurrency and queueing guidance
- Retry/backoff behavior
- Recovery/runbook instructions

## Quick comparison

```bash
curl https://api.example.com/openapi.json   # schema (auto-generated)
curl https://api.example.com/docs           # human docs UI
curl https://api.example.com/agents         # plain-text runtime guide
```

## Suggested content for `/agents` (not required)

- Auth methods and token endpoints
- Base URLs for production/sandbox
- Versioning policy and deprecation windows
- Rate limits and retry guidance
- Idempotency contract
- Pagination contract
- Error model summary
- OpenAPI/doc links
- Runtime guidance: health, concurrency, recovery

These are suggestions, not strict required fields.

## Optional structured companion

If teams want strict machine parsing, they may also publish `/agents.json`.
That JSON is optional and should mirror the plain-text guide.

## Project structure

- `spec/slashagents-v0.1.md`: draft convention
- `examples/agents.txt`: plain-text example
- `examples/agents.json`: optional JSON suggestion example
- `site/`: public launch page

## Status

Draft `v0.1` for community feedback
