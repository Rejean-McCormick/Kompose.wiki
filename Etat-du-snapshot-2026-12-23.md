# Source review — 23 December 2026

**Kompose — 0.2.0 (reference implementation)**

The source compiles a confidential teacher review plan and suggestions from versioned owner scenario definitions.

## Scope

Documentary reconciliation of the 23 December 2026 SmartDump. Historical results retain their dates; source presence does not imply a test run, admission or activation.

## Source observations

- compile_education_plan checks the kontexte.elastic-catalog/1 source version before composing koa.education-plan/1. It rejects activities outside the mission, invalid offer dependencies, duplicate offers and cross-role offer prerequisites.
- Steps require human review. The full plan contains role-scoped fragments and is confidential teacher input; it is not the public preview.
- The resource-candidate helper is teacher-only; suggestions must not copy private fragments or grant contact. Akor reviews the composition, while Orgo alone owns operational task transitions and permissions.
- The existing synthetic Tandem preview and pure local simulation remain distinct from live dispatch, school identity or production admission.

## Owner repository sources

| Repository-relative file | SHA-256 of captured source |
|---|---|
| `pyproject.toml` | `2aae7c7f37ac0e6be02b20507332da7b3f03f8db10534315a6bc191aeffc7f7c` |
| `README.md` | `27ecbc2e07d54df8b211c6d82df57702c0c643af1ab3968a47f09cea2aa2823b` |
| `src/kompose/education_plan.py` | `afc79a64647aa7e408fcad055961af972abc184717ab499d2079cb3dba92f2c2` |

## Wiki navigation

- [Home](Home)
- [API and Contracts](API-and-Contracts)
- [Teacher Console](Teacher-Console)
- [Project Status](Project-Status)

## Limits of this update

This page reflects supplied snapshots, not live GitHub. The 32 wiki pages excluded from the SmartDump by its security policy are not reconstructed. No product test, build, database access, publication, contract change or index mutation was performed for this page.
