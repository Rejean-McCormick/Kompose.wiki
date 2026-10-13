# Testing, Validation, and What “Passing” Means

The **v0.2.0** repository includes unit tests and capsule validators. They check **local reference functions**, not the qualities of a production deployment.

## Commands

```bash
PYTHONPATH=src python3 -m unittest discover -s tests -v
PYTHONPATH=src python3 -m kompose.cli validate examples/capsule-rivieres
PYTHONPATH=src python3 -m kompose.cli demo-flow examples/capsule-rivieres
```

Optional additional validators: `python3 -m pip install -e '.[dev]'`.

## Covered by tests

- Schema consistency and capsule references.
- Selection quota and simple allocation rules.
- Rejection of unknown answers and `demo` content outside demo mode.
- Deterministic narrative prompt triggering.
- Entry and session-state preconditions.
- Lifecycle transitions, pause, and resume.
- Mission dependencies and proposed guardian transfers.
- Example data, identifiers, and selected contract integrity checks.

## Not established by tests

- Psychometric validity of adaptive assessment.
- Fairness of the not-yet-implemented global allocation solver.
- Real SSO/server security or network resilience.
- Educational compliance, interface accessibility, or accuracy of actual historical sources.

## Quality before contributing

Update contracts and documentation **together** with rule changes; add regression tests; use fictional test data; test access denial; mark breaking changes and document migrations.

[[Home|← Home]] · [[Contributing-and-ADRs|Contributing →]]
