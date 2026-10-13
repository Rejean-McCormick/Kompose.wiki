# Integrating KOMPOSE with KOR or Another Client

KOMPOSE is an **independent product**. KOR may act as an **optional narrative client** that receives session events and renders roles, prompts, and Kristal readers. Neither product must adopt the other's UI.

## Information a client may receive

- Current phase and permitted actions for **the specific participant**.
- That participant's role and visible missions.
- Narrative messages addressed to an authorized audience after relevant events.
- A documentary answer after server-side access authorization.

## Information a client must not receive

- Students' individual grades or rankings.
- Affinities, aversions, accommodations, or confidential teacher decisions.
- Unnecessary real school identities.
- Unpublished documents or content without granted access.

## Adapter contract

`examples/integrations/kor.adapter.example.json` describes possible capabilities, using `contracts/schemas/integration-manifest.schema.json`. It is an **example**, not a functioning connection.

## Recommended integration steps

1. Identify the client and its identity model without transferring unnecessary private data.
2. Negotiate capabilities and allowed audiences.
3. Map role, mission, phase, prompt, and Kristal contracts.
4. Test access denial and student–teacher isolation.
5. Implement resumability, idempotency, and version management.
6. Run automated contract tests before any live rollout.

### Concrete example

Following `session.roles_publies`, a client may tell the relevant student **“Your role is available”**, then request that student's authorized missions. It must **not** receive any ranking that may have preceded the assignment.

[[Home|← Home]] · [[API-and-Contracts|API →]]
