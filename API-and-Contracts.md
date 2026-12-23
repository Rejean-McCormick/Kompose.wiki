# Contracts and Illustrative API — Not Hosted

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** compile_education_plan checks the kontexte.elastic-catalog/1 source version before composing koa.education-plan/1. It rejects activities outside the mission, invalid offer dependencies, duplicate offers and cross-role offer prerequisites. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Snapshot contract reference

[Contract shapes in the snapshot](Snapshot-Contract-Reference). Illustrative OpenAPI, not a hosted service. Preview and mock replay do not grant operational authority.

**Snapshot references:** `contracts/openapi.yaml`, `contracts/schemas/kontexte-preview.schema.json`, `contracts/schemas/orgo-mock-replay.schema.json`, `contracts/schemas/access-grant.schema.json`.


## P1 validation command and trust boundary

From the repository root, with Python available, run in PowerShell:

```powershell
$env:PYTHONPATH='src'
python -m kompose.cli verify-ekole-preview examples/integrations/ekole-fete-sorciere.synthetic.json
```

The reader rejects duplicate JSON keys, symlinks, input over 128 KiB and undeclared fields. The 11 steps and normalized UUIDs in the sample do not establish actual Orgo tasks or their permissions. `lifecycle.py` and `coordination.py` remain pure simulation models. A future operational transition requires an independently authenticated Orgo decision.

**Snapshot references:** `docs/TANDEM_P1_ORGO_EKOLE_ALIGNMENT.md`, `src/kompose/cli.py`, `src/kompose/lifecycle.py`, `src/kompose/coordination.py`.


> **December 7, 2026 update:** Kompose validates synthetic Tandem previews and models pure simulations; Orgo alone owns operational school workflow transitions. See [Tandem P1 Validation Boundary](Tandem-P1-Validation-Boundary). Dated evidence below retains its original scope.

The source repository includes `contracts/openapi.yaml`, versioned JSON Schemas and the event catalog. These describe **proposed** operations; the `.invalid` example server address is intentionally non-functional. **No network service is implemented** by KOMPOSE.

## Proposed session API (not operational Tandem routes)

| Method | Route from OpenAPI | Conceptual purpose |
|---|---|---|
| POST | `/sessions/join` | Join with externally authenticated school identity |
| GET | `/sessions/{sessionId}/snapshot` | Filtered session view |
| GET | `/sessions/{sessionId}/roles` | Role view |
| POST | `/sessions/{sessionId}/role-choices` | Eligible supervised choice |
| POST | `/sessions/{sessionId}/kristals/{kristalId}/access-requests` | Request access through future authorization |
| POST | `/teacher/sessions/{sessionId}/commands` | Teacher-led simulated session controls in the design |
| POST | `/teacher/sessions/{sessionId}/phases/advance` | Shared phase transition in the design |
| POST | `/teacher/sessions/{sessionId}/kristals/{kristalId}/guardians/transfer` | Proposed supervised transfer |

These are **not Orgo Case/Task/Signal endpoints**, nor do they grant KOMPOSE authority to advance operational Tandem workflows. Future integrations must use the canonical Orgo contracts, explicit permissions and release checks.

## Existing local data contracts

- `contracts/schemas/` contains capsule, mission, phase, role, Kristal and other model definitions, plus `kontexte-preview` and `orgo-mock-replay` definitions.
- `src/kompose/tandem_handoff.py` enforces an exact allowed key set for the **synthetic** Ekole P1 teacher preview; this is not a deployed API.
- `contracts/events.md` describes reference event names. Their existence does **not** imply a production broker or durable outbox.
- Versioned knowledge stays under editorial control; event and user-facing projections must not expose private data.

## Validation is not authorization

- B6 receipts tagged `orgo_mock_fixture` are fictional data; `human_reviewed` does not authenticate a teacher.
- A valid Ekole preview always yields `runtime_admitted: false`, `permissions_verified: false`, and `world_release_verified: false`.
- Tenant/World/WorldRelease UUID parsing checks syntax, not ownership, signature or release existence.

**Primary references:** `contracts/openapi.yaml`, `contracts/events.md`, `docs/adr/0008-tandem-orgo-operational-authority.md`, `docs/TANDEM_P1_ORGO_EKOLE_ALIGNMENT.md`, and source tests.

[← Home](Home) · [P1 strict verifier](Ekole-P1-Preview) · [Architecture →](Architecture)
