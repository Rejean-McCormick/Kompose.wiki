# Contract shapes in the snapshot

**Snapshot / référence : 2026-12-07.** Illustrative OpenAPI, not a hosted service. Preview and mock replay do not grant operational authority.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](API-and-Contracts) · [Home](Home)

## `contracts/openapi.yaml`

SHA-256: `d05541cdc5274dbaeeabdd16053621f30ca8491cf9340626ea2839bfc22382c5`

OpenAPI `3.1.0` — KOMPOSE — API de référence d’orchestration pédagogique; version `0.2.0`. Routes below are declarations, not live checks.

| Method | Path | Operation / summary | Declared response codes |
|---|---|---|---|
| POST | `/sessions/join` | joinSession | 200, 403, 410 |
| POST | `/sessions/{sessionId}/kristals/{kristalId}/access-requests` | requestKristalAccess | 202, 403 |
| GET | `/sessions/{sessionId}/kristals/{kristalId}/answers/{questionId}` | readKristalAnswer | 200, 403, 404, 423 |
| GET | `/sessions/{sessionId}/kristals/{kristalId}/questions` | listKristalQuestions | 200, 403 |
| POST | `/sessions/{sessionId}/role-choices` | chooseRole | 200, 403, 409 |
| GET | `/sessions/{sessionId}/roles` | listRoles | 200 |
| GET | `/sessions/{sessionId}/snapshot` | getSessionSnapshot | 200, 403, 404 |
| POST | `/teacher/sessions/{sessionId}/assignments/preview` | previewAssignment | 200, 409 |
| POST | `/teacher/sessions/{sessionId}/assignments/publish` | publishAssignments | 200, 403, 409 |
| POST | `/teacher/sessions/{sessionId}/commands` | transitionSession | 200, 403, 409 |
| POST | `/teacher/sessions/{sessionId}/kristals/{kristalId}/guardians/transfer` | transferGuardian | 200, 403, 409 |
| POST | `/teacher/sessions/{sessionId}/phases/advance` | advanceSessionPhase | 200, 403, 409 |

## `contracts/schemas/kontexte-preview.schema.json`

SHA-256: `5009f63b328532f6f6903aa45563e14f1491895f377afe79d43fa63aa87b05b9`

- `$id`: `"https://kompose.invalid/schemas/kontexte-preview.schema.json"`
- `title`: `"KOMPOSE - Kontexte preview, simulation only (B6)"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="kompose.kontexte-preview/1" |
| `preview_only` | yes | const=true |
| `canonical_runtime` | yes | const="orgo" |
| `dispatch_allowed` | yes | const=false |
| `scenario` | yes | type="object"; additionalProperties=false |
| `roles` | yes | type="array"; minItems=1; items: type="object" |
| `steps` | yes | type="array"; minItems=1; items: type="object" |
| `fragments` | yes | type="array"; items: type="object" |
| `joins` | yes | type="array"; items: type="object" |
| `curriculum` | yes | type="object"; additionalProperties=false |
| `handoff` | yes | type="object"; additionalProperties=false |
| `warnings` | yes | type="array"; items: type="string" |

## `contracts/schemas/orgo-mock-replay.schema.json`

SHA-256: `3826f905e09bf3613445db19a092be04f9f0577814d9455e7f3fbfe48c56dee3`

- `$id`: `"https://kompose.invalid/schemas/orgo-mock-replay.schema.json"`
- `title`: `"KOMPOSE Orgo mock replay (B6) - not execution"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="kompose.orgo-mock-replay/1" |
| `status` | yes | const="demonstration_only" |
| `canonical_runtime` | yes | const="orgo" |
| `orgo_operations_performed` | yes | const=0 |
| `session_state` | yes | enum=["preview_open","paused"] |
| `completed_steps` | yes | type="array"; items: type="string" |
| `ready_steps` | yes | type="array"; items: type="string" |
| `authorized_fragment_ids` | yes | type="array"; items: type="string" |
| `evidence` | yes | type="object"; additionalProperties=false |
| `accepted_event_count` | yes | type="integer"; minimum=0 |
| `duplicate_count` | yes | type="integer"; minimum=0 |
| `events` | yes | type="array"; items: type="object" |

## `contracts/schemas/access-grant.schema.json`

SHA-256: `212ecfcc5ca90dd0e7be7b8305ab7f691d869ee6098042f61a272d7dfdeb5a5a`

- `$id`: `"https://kompose.invalid/schemas/access-grant.schema.json"`
- `title`: `"KOMPOSE access-grant"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `id` | yes | type="string"; minLength=1 |
| `session_id` | yes | type="string"; minLength=1 |
| `kristal_id` | yes | type="string"; minLength=1 |
| `kristal_version` | yes | type="string"; minLength=1 |
| `recipient_id` | yes | type="string"; minLength=1 |
| `granted_by` | yes | type="string"; minLength=1 |
| `expires_at` | yes | type="string"; minLength=1 |
| `revoked` | yes | type="boolean" |
