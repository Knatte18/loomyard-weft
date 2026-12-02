---
round: 2
exclude_lenses: []
focus:
  - "Cross-module pass target files: on every site that runs the pass (the walk, clone, `lym fabric reconcile`, the single-pair reconcile), does a tuned hub `tapestry.yaml` value always reach `jacquard.yaml` before the stub rewrite, with the seed running inside each module's own turn of `ReconcileHubWideAt`?"
  - "Leaf-level moves: does the cross-module move drop an old leaf only when that same leaf path is already set in the new module, as against `yamlengine.MoveKeys` judging per table entry?"
  - "Settings-block names: which callers of `configreg.PrepareRunSettings` move an old name in memory and which refuse it, so the board's `run_settings` write and the read paths behave as D4 and D5 state?"
  - "Failure and commit paths: does a walk that fails after the cross-module pass restore every file the pass removed or created, and does each such file reach the walk's commit lists?"
---

No lens is excluded: every lens that ran carries a MEDIUM or worse finding, or its area is in the focus.
