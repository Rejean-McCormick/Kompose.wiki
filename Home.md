# KOMPOSE — Official Reference Wiki

**KOMPOSE** is an independent orchestration engine for collaborative learning experiences. A class enters a **capsule**, explores available roles, completes a diagnostic assessment, receives a teacher-supervised role assignment, then progresses through missions, interactions, and documented **Kristals**. The teacher retains final authority.

> **Project status — v0.2.0: technical reference and local simulation, not a product ready for use with real students.** No hosted web application, school single sign-on (SSO), or production database is included.

## Start here

| I want to… | Read |
|---|---|
| Understand the product | [[Overview|Vision and scope]] |
| Run the local demonstration | [[Quick-Start|Quick start]] |
| Follow a session from start to finish | [[Capsule-Journey|Capsule journey]] |
| Understand the nine responsibilities | [[Modules|Modules and responsibilities]] |
| Integrate another application, including KOR | [[Integrations-and-KOR|Integrations and KOR]] |
| Review the security model | [[Security-Privacy-and-Fairness|Security and fairness]] |
| See what remains to be built | [[Roadmap|Roadmap]] |

## The architectural promise

**KOMPOSE determines *when* a learning or narrative action should happen and *for whom*; client applications decide *how* to present it.** KOR is one possible client, not another name for KOMPOSE.

```mermaid
flowchart LR
  A[Teacher] --> B[KOMPOSE]
  C[Students / Entry Door] --> B
  B --> D[Diagnostic and role assignment]
  B --> E[Phases, missions, events]
  B --> F[Kristals and access rights]
  B --> G[KOR or another interface]
  H[School services and content] --> B
```

## Non-negotiable rules

- A capsule access code **does not replace** school authentication.
- Sensitive information (individual assessment results, relationships, accommodations) is **never disclosed** to other students or narrative clients.
- The “top third” role-selection policy is **optional** and permissible only with demonstrably comparable assessments; no public ranking.
- Safety and accessibility constraints take precedence over role preferences.
- A Kristal is versioned knowledge; its **guardian is a separate, temporary responsibility**.
- The documentary reader selects approved responses: **no generative AI**.
- Teachers approve role publication and may intervene, pause, and resume.

## Technical status

The repository provides **OpenAPI/JSON Schema contracts**, a local Python reference rule engine, fictional example data, and tests (`src/kompose/`, `contracts/`, `examples/`, `tests/`). It does not provide an authentication server or a complete role-allocation solver. See [[Project-Status|Project status]] and [[Roadmap|Roadmap]].

**Explore:** [[Glossary]] · [[FAQ]] · [[Contributing-and-ADRs|Contributing and ADRs]]
