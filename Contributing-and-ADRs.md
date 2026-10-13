# Contributing, Versioning, and Architecture Decisions

v0.2.0 is a reference repository designed to support future integrations. Its invariants must survive even if other services eventually absorb the functions.

## Contribution process

1. Explain the need and impacts on students, teachers, content, security, and data.
2. Identify affected domain aggregates, ports, and contracts.
3. Add/update tests, schemas, and examples **without real children's data**.
4. Propose an **ADR** for new structural decisions.
5. Run [[Testing-and-Validation|validation]] and clearly identify unimplemented behavior.

## Architecture Decision Records

Located in `docs/adr/`:

| ADR | Decision |
|---|---|
| 0001 | Browser access; no mandatory USB keys |
| 0002 | Kristal knowledge is separate from its guardian |
| 0003 | Deterministic reader without generative AI |
| 0004 | Teacher-approved role assignment |
| 0005 | Contextualized historical perspectives |
| 0006 | Independent KOMPOSE; optional KOR integration |
| 0007 | Pause/resume, phases, and dependencies |

## What each artifact is for

- **ADRs:** decisions, rationale, alternatives, and consequences.
- **Contracts:** required data structures, routes, and events.
- **Wiki:** readable team guide, not a replacement for normative schemas.
- **Changelog:** delivered changes and limitations by release.

## Licensing

The repository includes `LICENSE-TO-DECIDE.md`: **no redistribution license has been selected yet**. Do not assume it is open source or can be freely republished.

[[Home|← Home]] · [[Open-Decisions|Open decisions →]]
