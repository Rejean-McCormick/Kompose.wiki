# API, Events, and Contracts

The routes on this page are a **proposed OpenAPI specification**. They **are not hosted**; `https://kompose.invalid/api/v1` is intentionally a non-functional address.

## Illustrative endpoints

| Method | Route | Purpose |
|---|---|---|
| POST | `/sessions/join` | Join with authorized identity |
| GET | `/sessions/{sessionId}/snapshot` | Retrieve a filtered view of state |
| GET | `/sessions/{sessionId}/roles` | Browse available roles |
| POST | `/sessions/{sessionId}/role-choices` | Choose during an eligible turn |
| POST | `/sessions/{sessionId}/kristals/{kristalId}/access-requests` | Request document access |
| POST | `/teacher/sessions/{sessionId}/commands` | Transitions, pause, resume, closure |
| POST | `/teacher/sessions/{sessionId}/phases/advance` | Advance a shared milestone |
| POST | `/teacher/sessions/{sessionId}/kristals/{kristalId}/guardians/transfer` | Supervised guardian transfer |

Full request/response contracts and additional operations are documented in `contracts/openapi.yaml`.

## Contract principles

- State-changing commands require an **idempotency key** and expected version.
- Events include `event_id`, `schema_version`, `session_id`, `aggregate_id`, `occurred_at`, and minimal payload.
- Student and teacher views are **filtered server-side**, not merely hidden by CSS/UI.
- Sensitive information stays in **private channels**.
- Version conflicts are surfaced; decisions are never silently overwritten.

## Event families

Session entry and state (`session.*`), role publication, Kristal custody and access (`kristal.*`), mission/phase updates, and closure. The precise reference catalog lives in `contracts/events.md`.

## Versions and compatibility

The API targets `/v1`; JSON schemas have versions; documentary content is identified by `kristal_id + version`. Breaking changes require a new major contract and compatibility tests.

**Important:** contracts are neither security certification nor school-law compliance. Production needs IAM, persistence, audit, abuse prevention, and permission tests.

[[Home|← Home]] · [[Integrations-and-KOR|Integrations →]]
