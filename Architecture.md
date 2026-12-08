# Architecture — Source of Truth and Operational Boundaries

## Executable seams and fail-closed preview

The local reference separates role proposals, pure lifecycle replay and ingress validation. A preview is not an operational command: the P1 verifier accepts the closed synthetic contract, rejects duplicate JSON keys, symlinks, inputs larger than 128 KiB and extra fields. Canonical UUID formatting is a scope-confusion guard, not evidence that a World exists.

`ready` and `waiting` describe a dependency model. They cannot be used to release a hidden fragment, assign a child, award mastery or create an Orgo task. The reviewed plan can be passed to Akor for a separate authority request; only the authenticated Orgo path may admit it. A client or KOR adapter must not reimplement lifecycle transitions. See [Tandem P1 Validation Boundary](Tandem-P1-Validation-Boundary).

### Snapshot code landmarks (static review)

- `src/kompose/school_role_proposals.py` — `propose_roles`
- `src/kompose/lifecycle.py` — `SessionTransitionError`, `apply_session_command`
- `src/kompose/coordination.py` — `CoordinationError`, `validate_dependencies`, `ready_missions`, `advance_phase`
- `src/kompose/tandem_handoff.py` — `TandemHandoffError`, `verify_teacher_preview`, `verify_initial_design_preview`, `load_teacher_preview`
- `tests/test_tandem_ekole_handoff.py` — `InitialDesignGateTest`, `EkolePreviewGateTest`
- `tests/test_school_role_proposals.py` — `SchoolRoleProposalTests`

Owner documentation: `docs/18-architecture-ports-adapters.md`, `docs/TANDEM_P1_ORGO_EKOLE_ALIGNMENT.md`. Test files are present in the snapshot; their execution was not repeated for this wiki review.

## Implemented vs. proposed

KOMPOSE is a standalone **design, validation, and simulation reference**. Its pure Python functions model educational session states and dependencies; **they do not manage real Tandem operations**. KOR remains an optional client application, and Orgo remains the sole operational authority. See source ADRs **0006** and **0008**.

```mermaid
flowchart TB
  subgraph Source[Source definitions]
    K[Kontexte mission and role definitions]
    C[Versioned capsule examples / contracts]
  end
  subgraph Kompose[KOMPOSE — local only]
    B[B6 compile_preview and role projections]
    R[Pure rule and lifecycle simulations]
    E[Ekole P1 JSON shape verifier]
  end
  subgraph Authority[External operational systems — NOT connected in this repo]
    O[Orgo: real Cases, Tasks, transitions, dispatch, permissions]
    W[Orgo_Worlds: tenant, World, release]
    ED[Ekole: authorized educational projections]
    I[School identity and content services]
    U[KOR or other optional UI]
  end
  K --> B
  C --> R
  B -. reviewed future handoff .-> O
  ED -. synthetic fixture only .-> E
  E -. no admission or rights proof .-> O
  O --> W
  O --> ED
  O --> U
  I -. proposed adapters .-> O
```

**No arrow above labelled as a proposed or fixture-based connection is a deployed API integration.**

## Source modules

| Local module | Implemented role | Explicit limit |
|---|---|---|
| `lifecycle.py`, `coordination.py`, `entry.py` | Pure demonstration transitions, prerequisites, join checks, dependencies and guardian-transfer proposals | No persistence, IAM, or Orgo operations |
| `reader.py`, `events.py`, `validation.py` | Deterministic, synthetic document lookup, prompt selection, capsule checks | No real content approvals or audience service |
| `kontexte_preview.py` | B6 non-executable preview, role projection and fallback proposal | Never assigns students, remaps course IDs or creates Cases/Tasks |
| `mission_replay.py` | Ordered, idempotent **fictional** Orgo receipt replay | Fixture assertions are not signed teacher approval |
| `tandem_handoff.py` | Strict Ekole P1 JSON file shape verifier | No permission, WorldRelease, identity, or operational admission check |
| `cli.py` | Local access to the demonstrators | No server |

## Proposed ports, not installed adapters

The design discusses identity, diagnostics, role allocation, source content, persistence, audit, presentation, and events. The **OpenAPI `/v1` routes are specifications, not endpoints**. A future adapter must document who owns each operation and its authorization, tenancy, versioning, and rollback checks.

## Authority matrix

| Data/operation | Canonical authority | KOMPOSE role |
|---|---|---|
| Kontexte scenario definitions | Kontexte | Local validation and safe plan preview |
| Real operational Case / Task / Signal | **Orgo** | No mutation |
| Tenant, World, WorldRelease | Orgo_Worlds / authoritative services | Syntax only in P1 fixtures |
| Teacher-facing learning projection | Ekole / authorized school services | Synthetic preview format check |
| Narrative rendering | KOR or another authorized client | Optional example manifest only |
| Editorially approved Kristals | Content/editorial authority | Local demo reader and contract rules |

[← Home](Home) · [Boundary details](Tandem-Orgo-Boundary) · [Contracts →](API-and-Contracts)
