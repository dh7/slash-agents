# Agents Endpoint Standard

A convention for APIs to expose a single machine-readable entry point for AI agents.

## Goal

Given only an API base URL, an agent should be able to request:

- `GET /agents`

and get the runtime metadata required to use the API without searching docs across the web.

## Canonical route

- `GET /agents` (canonical)

## Optional compatibility routes

- `GET /.well-known/agents`
- `GET /.well-known/agent-api`

If present, these SHOULD return the exact same document as `/agents` (or redirect to it).

## What the document includes

- Auth methods and token endpoints
- Base URLs for production/sandbox
- Versioning policy and deprecation windows
- Rate limits and retry guidance
- Idempotency contract
- Pagination contract
- Error model (machine-parsable)
- OpenAPI/doc links
- Optional health/status URL

## Project structure

- `spec/agents-endpoint-v0.1.md`: draft specification
- `examples/agents.json`: reference payload
- `site/`: public launch page

## Principles

- Operational metadata only, not full endpoint schemas
- OpenAPI remains source of truth for endpoint contracts
- Deterministic defaults to reduce agent mistakes

## Related efforts

- `llms.txt`: website-level LLM context at `/llms.txt`
- OpenAPI: endpoint contract format for HTTP APIs
- A2A Agent Card: agent discovery pattern at `/.well-known/agent-card.json`

This project is API-operation focused: one route (`/agents`) for runtime execution metadata.

## Status

Draft `v0.1` for community feedback
