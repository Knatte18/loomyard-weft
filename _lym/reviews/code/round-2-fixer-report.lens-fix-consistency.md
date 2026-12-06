```yaml
lens: fix-consistency
outcome: reported
```

Lens fix-consistency: check the F2 change set (two new phases in `finalize_queue_bisect_test.go`, `PushNow` moved in `landlocally_integration_test.go`, `_lym/landing/summary.md` edits) against its surroundings.

**Finding 1: LOW.**
- Changed text: `_lym/landing/summary.md`, Times section, bullet "The figures were measured before the leave-out batch, the fixer-change leader, the memory-pressure stop mid-bisection and the removed landing commit came back as phases of the flows; they were not measured again."
- The F2 fix added two more live phases to `TestFinalizeQueue_BisectsAFailedBatch`. These are `ABudgetOnlyBisectionPrefixGivesUpTheBatchWithNoFailedOutcomeOrFixer` and `AMemoryPressureStopOnTheFirstGateHaltsTheLeaderWithNoBisection`.
- The bullet's list of phases brought back after measurement does not name them, and the bullet beside it calls the finalize queue flows "21 to 37 s each", a figure taken before they were added.
- A reader would take those figures to cover the current flows.
- Fix: add the two phases to the "not measured again" list, or reword the bullet so it needs no enumeration.

**Checked, consistent:**
- The "Weaker or dropped checks" list: the two bullets the fix removed (budget-only/first-gate pressure, `PushNow`) match what the tests now assert, and the two that remain (resume refusal, fast-forward conflict) are untouched.
- The `finalize_queue_bisect_test.go` file header and the test's doc comment: both still describe the file's phases.
- The `PushNow` move: the "three" step's pair-entry `PushNow` assertion still follows its own check, so the moved assertion left no twin stale.

**Tool calls:** none; my context already held every file the lens needed.

No throwaway repositories created.
