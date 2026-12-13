```yaml
lens: fix-code-correctness
outcome: reported
```

Task: a correctness check of the code the fix changed.

**MEDIUM: the new tent checks in `EndSession` (`internal/pairteardown/teardown.go`) and `EndForCancel` (`cancel.go`) make the untagged teardown tests depend on the shell's `LYM_TENTED` value.**
- Take a test run started from a tented session, with `LYM_TENTED=1`. `TestEndForCancel` and the `EndSession`/`Run` tests in `teardown_test.go` now get `NoBrokerRequest` before any fake is called, so they fail. Before the fix the fakes replaced `reedEngine` and they passed.
- The only `TestMain` I saw in the package is in `testmain_integration_test.go`, and tmuxkit unsets the mark (`tmuxkit.go:620`). A tier0 build has no such `TestMain`.
- My grep of `gatecli`, `gateslot` and `testkit` found no other place that clears the mark, and the tier0 env in the gate config does not clear it either.
- The gate passed here only because this session is untented. I did not run the tests with the mark set.
- A fix would be an injectable `tented func() bool` field on `Teardown` (`New` sets `tenting.Inside`), or an untagged `TestMain` that clears the mark.

**LOW: `RemoveHandedOverPair` and `RemoveOrphanPair` (`leftover.go`) still act before the tent refusal.**
- Called inside a tent, `RemoveHandedOverPair` runs `EndSubjectProcesses`, which ends the run's processes, and only then reaches the refusing `EndSession`.
- `RemoveOrphanPair` likewise builds its owner-archive step (tags pushed to origin, uncommitted files committed) before the session end.
- The `doc.go` line "The session end and the cancel refuse inside a tent before they end anything" holds for `EndSession` itself, but not for these two callers. The order predates this change, and I did not check whether a tented verb reaches either one.

I found nothing wrong in the changes to `stopAll`, `start`, `HubDeps` or `wireLocation`'s message, or in the helpers moved to `busy.go`. `Run` writes nothing between its landing check and `EndSession`. No test was added, so there is none to check against the defect.

Extra tool calls:
1. Read `Run` in `teardown.go` and the callers in `leftover.go`, because my context had only the `EndSession` region and a one-line grep hit.
2. Grepped for tent-mark handling in the test and gate packages, the tmuxkit `Main` and the test file headers, because my context did not show how tests treat `LYM_TENTED`.

I created no throwaway repositories.
