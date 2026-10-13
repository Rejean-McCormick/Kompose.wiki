# Orchestrating Missions, Phases, and Events

KOMPOSE tracks adventure state and evaluates **deterministic conditions** that make missions, access rights, or narrative prompts available. Client interfaces choose the visual presentation and delivery channel.

## Session lifecycle

`brouillon → pret → inscriptions → diagnostic → attribution → validation → aventure → terminee`, with `suspendue` and `annulee` also supported. These are the **existing domain state identifiers** in the reference code. Transitions depend on teacher authority, expected session version, and preconditions.

Demonstration booleans such as “content ready” or “diagnostic reviewed” **are not production evidence**: real evidence must come from authoritative services and be auditable.

## Mission dependencies

A mission may specify `depends_on` prerequisites; for example `MIS-COMPARAISON` follows `MIS-RECHERCHE` and `MIS-DEMANDE`. The graph must be **acyclic**; a mission only opens when its prerequisites are satisfied.

## Synchronized phases

A teacher may move the class through shared milestones (`exploration`, `enquete`, `synthese` in the demo). Advancing must not circumvent security, access restrictions, or accessibility requirements. Any pedagogical override needs an explicit rationale and audit record.

## Narrative prompts

`PromptDefinition` links an authorized event/condition to a scripted message and allowed audience. For example, after `kristal.acces_accorde`, deliver a prompt to **the relevant requester**, not another student or a broad audience. The triggering private data must never leak.

### Target production transport

Commands should **atomically** persist state, version, event, and audit record. A durable outbox subsequently carries events; consumers deduplicate by stable identifiers. Version conflicts return controlled errors. **v0.2.0 does not implement this infrastructure.**

## Absent guardian

KOMPOSE may recommend a custody transfer but cannot silently confirm it. The teacher approves the transfer or selects an alternative path. The Kristal's editorial version stays unchanged.

[[Home|← Home]] · [[API-and-Contracts|Contracts →]] · [[Teacher-Console|Teacher console →]]
