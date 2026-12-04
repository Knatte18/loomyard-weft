---
round: 1
focus:
  - "Statements of the old placement rule: search every doc, doc comment, config template comment and CLI help text that says what keeps a tier run off the farm, what `gate.tiers.<tier>.farm: false` or `beam.gate_host` decides, or when a farm pass with missing-program skips is rerun, including text outside the diff such as `internal/gateslot/doc.go`, `internal/gateslot/template.yaml`, `internal/dobbyengine/template.yaml`, `internal/gatecli/doc.go` and `docs/gate-farm.md`. Does each still hold for an upkeep call with no `--host`?"
  - "Local fallbacks on an upkeep call: the amended board entry puts the upkeep tiers on this machine only when no farm is reachable. Walk every path in `internal/gatecli` by which such a run still executes locally with a farm up (the `farmBar` bars, `placeTier` causes, `result.fallback`, `farmRerunCause`, the budget re-run). Which of them does the entry or the parent's added decision allow, and do `docs/gate-farm.md`, the `farmdoc.go` text, the commit messages and `_lym/landing/summary.md` describe the remaining ones accurately?"
  - "A standing farm pass with skips (`farmRerunCause` with `toolSkipsStand`, `report`, `toolSkipLine`): trace what happens afterwards to the pass (green carry, run record, budget check and its re-run, exit code, what the board-tidy agent sees). Does the call's output name the skipped tests as the docs and the change description say it does?"
  - "Upkeep tests that start a test farm of their own: enumerate the tests marked `//lym:only upkeep` and, for each that starts a farm, check what it needs inside a farm run. Does the diff meet the entry's demand that each passes there or carries a skip naming why, read together with the parent's added decision?"
  - "`_lym/landing/summary.md` claims about things the diff does not show: which tests are .NET fixture tests, the skip reasons they give on the farm, the root-mode test's subordinate-uid skip, that the Go tests starting a test farm already pass in farm runs, and its mention of separate work. Check each against the code and the rubric's rules on claims without figures and on names of the tooling."
---

Seed focus for the single-commit-pair change in `internal/gatecli`, `internal/gateslot` and `docs/gate-farm.md`.
The answer key is the decision record alone, including its parent entry dropping the live upkeep demonstration.
