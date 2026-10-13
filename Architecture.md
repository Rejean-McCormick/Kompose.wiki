# Architecture — Ports, Adapters, and Boundaries

## Logical architecture

```mermaid
flowchart LR
  subgraph Clients
    E[Entry Door]
    T[Teacher console]
    K[KOR / another UI]
  end
  subgraph KO[KOMPOSE]
    O[Orchestrator]
    L[State machine]
    M[Missions / phases / events]
    R[Kristals / access]
  end
  subgraph Ports[External services]
    ID[School identity]
    DI[Diagnostic]
    AS[Allocation]
    CO[Editorial content]
    DB[(Storage / audit)]
  end
  E --> O
  T --> O
  O --> K
  O --> L
  O --> M
  O --> R
  ID --> O
  DI --> O
  AS --> O
  CO --> R
  O --> DB
```

The product boundary is explicit: **KOMPOSE is not KOR**. It orchestrates events without dictating their representation in an external interface. It likewise does not own school identity, validated assessments, or the editorial content system.

## Proposed ports

`IdentityPort`, `DiagnosticPort`, `AllocationPort`, `ContentPort`, `PersistencePort`, `AuditPort`, and `PresentationPort`.

## Migration principles

Over time, other services may absorb orchestration functions, **provided that** public contracts, access controls, document versions, and educational invariants survive. Each migration must identify a data owner, include compatibility tests, and provide a rollback plan.

## What works today

Local Python functions and schemas cover a reference Entry Door, state transitions, phases and dependencies, selection quotas, deterministic documentary lookup, prompt selection, and validation. This is not a complete deployment architecture.

[[Home|← Home]] · [[Domain-Model|Domain model →]] · [[API-and-Contracts|Contracts →]]
