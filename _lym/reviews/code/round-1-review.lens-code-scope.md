```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced the diff's changes to the board entry's goal points.

**Decisions** (the record has a decision record alone, with no `Added after Discussion` entries):
- **G1**: decide whether cheap source-scan guards such as the tier guard should also run in the batch gate, at least over the test files the batch changed.
- **G2**: close the task if the `//lym:only` restriction is meant to stay.

**Per change**
- **C1**, the new `internal/tierlint` package (`FileFailure`, `Lint`, `TestFunctions`, `WayForward`, doc, tests): traces to G1. It is the in-process check over changed test files.
- **C2**, `impactset.buildConstraint` exported as `BuildConstraint`: forced by C1.
- **C3**, the `cmd/lym` guards (`tiertags_test.go`, `tierpurity_test.go`, `llmtier_test.go`) switched to `tierlint`, with the fixture table moved: forced by C1.
- **C4**, the `tiers` lint step (`gateslot.LintTiers`, config validation and its test row, `runLints` case, `lintWayForward` entry, template comment, `gatecli` doc, `TestRunLints_TierRule`): traces to G1.
- **C5**, the `lym loom lint-tiers` verb (`linttiers.go`, `cli.go` wiring, lightweight-wiring and arm-seed rows, integration test): forced by C4 under `PATTERN-gate-slot`'s rule "Adding a mechanical gate means adding its verb and its parity check in the same task".
- **C6**, the stencils (`gatefix-body-card.md` way forward, `webster-body-implementer.md` allowed list) and the `websterengine` template test assertion: forced by C5.
- **C7**, the docs and PATTERN backgrounds (`docs/overview.md`, the `PATTERN-gate-slot` parity line, the `PATTERN-test-speed` enforcement text, card row and new guard-as-lint-step bullet): forced by C4 and C5. The new bullet documents the route C4 creates.

**Per decision**
- **G1**: built by C1 and C4, with C2, C3 and C5–C7 forced. The diff answers "yes, over changed test files" and moves the check to the `card` key instead of the batch key. The commit message and the change description give the reason. The step ships opt-in, and no template key lists it.
- **G2**: no change, which is correct because G1 is answered yes.

**Findings**

1. **LOW, decision.** Location: `internal/gateslot/template.yaml:30`.
   - **Summary:** The diff builds the mechanism G1 asks for but turns it on nowhere. This repository's hub keeps the late-only detection the board entry complains about until someone runs a config step after landing, and only the change description records that step.
   - **Evidence:**
     - `template.yaml:30`: `card: {tiers: [0], scope: card, lints: [comments, pattern], ...}` does not list `tiers`.
     - The change description says "add `tiers` to `gate.gates.card.lints` with `lym config gate` once this lands".
     - `_lym/config` holds `beam.yaml`, `loom.yaml`, `orch.yaml` and `sparse`, and no `gate.yaml`, so the diff cannot opt this hub in.
   - **Fix:** Leave the code in place and defer to the run's parent, who decides whether to run `lym config gate` to add `tiers` to `gate.gates.card.lints` for this hub after landing, or to file a board note for it.

No unrequested scope found: every change traces to G1 or is forced by a change that does.

Tool calls: none, because the inherited context held everything this lens needed.
