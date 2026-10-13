# Quick Start — Local Demonstrator

## Requirements

Python **3.10+**, a terminal, and the KOMPOSE repository. Demonstration functions use Python's standard library. The repository does not install a web server.

```bash
# From the repository root
PYTHONPATH=src python3 -m unittest discover -s tests -v
PYTHONPATH=src python3 -m kompose.cli validate examples/capsule-rivieres
PYTHONPATH=src python3 -m kompose.cli demo-flow examples/capsule-rivieres
```

To install the `kompose` CLI and optional schema-validation dependencies:

```bash
python3 -m pip install -e '.[dev]'
kompose validate examples/capsule-rivieres
```

## Try individual functions

```bash
# Top third: 20 students -> 7 turns
PYTHONPATH=src python3 -m kompose.cli quota 20

# Missions available at the beginning
PYTHONPATH=src python3 -m kompose.cli ready-missions examples/capsule-rivieres/missions.json

# Read a fictional, prewritten Kristal response
PYTHONPATH=src python3 -m kompose.cli read \
  examples/capsule-rivieres/kristals.json KR-ARCHIVES TERRITOIRE OCCUPANTS --demo

# Simulate a prompt triggered by a fictional event
PYTHONPATH=src python3 -m kompose.cli trigger \
  examples/capsule-rivieres/prompts.json kristal.acces_accorde \
  --audience demandeur --demo
```

The `--demo` flag signals **fictional** content; it never provides real authorization. A production Kristal reader requires server-side access checks that the CLI does not implement.

## Expected results

- Validation confirms consistency in the fictional example capsule.
- `demo-flow` prints a JSON report of a simulated session.
- `quota 20` prints `7`.
- The reader returns a predefined response rather than inventing new text.

## Troubleshooting

If Python cannot find the module, check the working directory and `PYTHONPATH=src`, or install the package. If the reader refuses content without `--demo`, that is expected: the example content is **not approved as real historical knowledge**.

[[Home|← Home]] · [[Rivers-Demo-Capsule|Example walkthrough →]] · [[Testing-and-Validation|Tests →]]
