```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry.

**Decisions** (the decision record alone is the answer key; it has no `Added after Discussion` entries):
- **G1:** the halt note keeps an agent's stop report intact. Line breaks are kept, the fence is longer than any fence in the report (or the report goes to a linked file), the fix sits where the newlines are lost, and the reader parses a multi-line reason.
- **G2:** `lym loom validate-description` finds the anchor from any folder of the worktree. Where it must keep refusing, the refusal names the expected folder and the `env -C` way forward.

**Per change:**
- **C1, shedengine `HaltReport`:** the new field on `StepResult` and `Result`, set at the halt-Stuck row in `stepLocked` and carried through `Run`, plus the `shedengine/doc.go` lines and the `step_test.go` `wantReport` rows. Traces to G1. The goal says to find where the reason loses its newlines and fix it there. That point is `stuckReason` in `internal/shedengine/run.go:51`, so a fix in shedengine is within scope even though the entry names loomcli and haltnote as the places to look. The `step_test.go` rows are forced by C1.
- **C2, loomcli halt hooks:** `blockedReason` in `halt.go`, its use in `loomAfterStep` and `loomPostRun` (`arm.go`), and the new `halt_test.go` rows. Traces to G1; the test rows are forced by C2.
- **C3, haltnote:** `fenceFor`, `isFenceLine`, `cutReason`, the `Parse` rewrite, the `haltnote/doc.go` line and the new `haltnote_test.go` row. Traces to G1, which asks for a longer fence and a reader that parses a reason with line breaks.
- **C4, resolver choice:** `verbReadsOnlyRunRecords` and `cwdResolver` in `arm.go`, with `armServing` and `resolvePersistentPreRun` in `cli.go` both moved to `cwdResolver`. Traces to G2. Pulling both callers onto one resolver choice is what lets the pre-run reconcile and arming both accept `validate-description`, so it is no separate scope. For `lint-comments` and `output-paths` the switch order changed but the two cases are disjoint, so their behaviour is the same.
- **C5, wiring test:** the `wiringArmWorktreeFileVerbs` subfolder arm of `validate-description`. Forced by C4 (G2).
- **C6, docs:** the `docs/overview.md` lines for both fixes and the `loomcli/doc.go` lines. Forced by C1–C4, since without them the docs go stale.

**Per decision:**
- **G1:** built by C1, C2 and C3; C6 updates the docs.
- **G2:** built by C4; tested by C5, documented by C6. The refusal half of G2 is conditional ("When it must keep refusing"). `lymcwd.ResolveInside` (`internal/lymcwd/lymcwd.go:148-156`) accepts every directory of the worktree and its records sibling, so the verb no longer refuses from inside the worktree. The summary's claim that the refusal text needed no change matches that, and leaving the text alone is no gap.

**Findings:** none. Every change traces to G1 or G2 or is forced by one that does, and both decisions are built.

**Tool calls:** none. My context already held everything this lens needed.
