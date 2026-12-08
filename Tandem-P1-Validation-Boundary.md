# Tandem P1 Validation Boundary

Kompose owns the independent validation of synthetic preview shape and initial design fidelity. It does not authenticate a teacher or execute the Orgo lifecycle.

## Two distinct checks

| Function in `src/kompose/tandem_handoff.py` | Guarantee | Not guaranteed |
|---|---|---|
| `load_teacher_preview(path)` / `verify_teacher_preview(value)` | Closed nine-field envelope and four-field task shape; regular file, no symlink, at most 131072 bytes; duplicate JSON keys refused | Actual release, teacher, or task state |
| `verify_initial_design_preview(preview, mission)` | Source mission is synthetic and private with spending/tax disabled; exact step order, task reference, role, dependency-derived initial state and empty fragments | Permission, dispatch or production execution |

The first accepts the display states `ready`, `waiting`, `in_progress`, `done`, `blocked`, one to 50 distinct tasks, and at most eight distinct fragment references per task. The second is stricter: only `ready`/`waiting` computed from previous dependencies and no fragments are admitted for initial handoff. An otherwise well-formed `done` is therefore not acceptable evidence for a new design.

```powershell
$env:PYTHONPATH='src'
python -m kompose.cli verify-ekole-preview examples/integrations/ekole-fete-sorciere.synthetic.json
```

Akor loads the owner validator directly rather than copying its rules. A P1 approval does not produce a live Work, Case, Task or teacher grant. Pure simulations in `lifecycle.py` and `coordination.py` retain their separate scope.

## Observed snapshot evidence, 2026-12-08

`PYTHONPATH=src python -m pytest -q tests` passed 76 tests, 160 subtests; five skipped. The unscoped collection also found duplicate test names inside installer payloads and did not run. The scoped result is for the main test directory, not all installers. In the independent five-repo harness, seven guarded Kontexte missions (63 steps) passed the owner checks; ten older missions were refused by the exporter. Mutations to the fête-sorcière preview (forged completed state, extra child field, changed role, wrong scope, reordered tasks) were all refused by Akor delegating to the installed owner validators. Orgo_Worlds was not available and the later review used a simulated report.

**Sources:** `src/kompose/tandem_handoff.py`, `tests/test_tandem_ekole_handoff.py`, `src/kompose/lifecycle.py`, `src/kompose/coordination.py`, and the installed Kontexte, Ékole and Akor modules. See [Testing and Validation](Testing-and-Validation).
