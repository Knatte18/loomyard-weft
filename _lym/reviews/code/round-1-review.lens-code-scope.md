```yaml
lens: code-scope
outcome: reported
```

The diff traces to the goal's aim, but it falls well short of that aim and does not meet either done-when condition, as I read them.

**Decisions** (the record has no `## Decisions` and no `Added after Discussion` entries, so these are the goal points of the board entry):
- **G1, Aim:** rewrite the `internal/loomcli` tests the way 42172d7c2 rewrote `internal/fabricengine`, as a few broad flow tests that each build one fixture and walk a whole flow.
- **G2, Done when 1:** every behaviour the old tests asserted is asserted by a flow test, or the change description names why it is dropped.
- **G3, Done when 2:** the package's git calls per tier run, as `lym gate report` gives them, fall by at least half.

**Per change → decision:**
- C1: the smoke flow drops from ten pairs to five (stand-in scenarios on one pair, runs-strand start folded into the llm start, unreplaceable-strand resume folded into the step-verbs scenario). Files: `smoke_test.go`, `smoke_attachprobe_test.go`, `smoke_drivingsurface_test.go`, `smoke_gate_test.go`. Traces to G1 and G3.
- C2: the driver-bootstrap test copies the driver-strand template, so its own template goes, and `driverShuttleConfig` now also sets liveness to every poll. Files: `integration_driverbootstrap_test.go`, `smoke_driverstrand_test.go`. G1 and G3; the shared template forces the config edit.
- C3: one hub copy per merged test: parked-run, broker-run, and resume refusal with the origin-record heal; `bootstrapheal_integration_test.go` is deleted. Files: `parkedrun_integration_test.go`, `brokerrun_integration_test.go`, `resumerefusal_integration_test.go`. G1.
- C4: the queued-Finalize tests become one flow over one copy (`finalize_queue_*_test.go`). G1 and G3.
- C5: the beam member's push becomes a step of the held-landings flow, on the template's own pairs (`parentpush_integration_test.go`). G1 and G3.
- C6: local landing merges the transient-stop and resume steps onto run two (`landlocally_integration_test.go`). G1 and G3.
- C7: the await recapture runs on the merge flow's copy, the board-push seam joins the pusher seams test, and the paused-pair guard joins the notice seams test. `pusher_integration_test.go` and `prepush_skip_integration_test.go` are deleted. Files: `aheadawait_integration_test.go`, `pusherfamily_integration_test.go`, `notifystamp_integration_test.go`. G1.
- C8: the reads, records and lint families get fewer pairs, a one-commit board seed, the note filer moved to the serial test, and dropped lint rows. Files: `readsfamily_*`, `recordsfamily_*`, `lintfamily_integration_test.go`. G3; the dropped rows fall under G2.
- C9: the PR-review mail row drop (`prreview_mail_integration_test.go`) and the single bad-reed start (`smoke_prebootstrap_integration_test.go`). G3 and G2.
- C10: cb335553a's fixes to shared state between merged steps. Forced by C1, C4 and C8.

No change lacks a trace, so no unrequested scope.

**Per decision → changes:**
- G1: C1–C8. Only partly built; see finding 2.
- G2: C3–C9 name most of their drops, with two gaps; see finding 3.
- G3: C1–C8 aim at it. Not met; see finding 1.

**Findings**

1. **BLOCKING, scope**, `internal/loomcli` package, change description `## Figures`. Done-when G3 is not met.
   - The description's own table puts the cut at about a fifth: tier1 7,763 → 6,307 and tier2 9,515 → 7,433. It says "short of the half the change aimed for."
   - The after figure is a census of `3ac949ca2`, not of the final tree, and that tree still failed four subtests. So no figure comes from the code under review.
   - Evidence: `_lym/landing/summary.md`, `## Figures` section, the table and the bullets under it.
   - The fix needs more consolidation, or the parent accepting the shortfall. The description cannot satisfy the condition as the code stands.

2. **MEDIUM, scope**, `internal/loomcli` tier1/tier2 tests. The aim of "a few broad flow tests", as 42172d7c2 did for fabricengine, is only partly built.
   - Top-level tests gated at tier 1 or 2 fall from 40 to 31, and the files holding them from 36 to 30. The package is still many narrow-to-medium tests, each over its own hub copy, not a few flows.
   - The description keeps several copies apart on purpose: the PR-review mail and notice seams tests, and the four beam-hub tests.
   - Evidence: the `git grep -c "tiergate.Require(t, [12])"` counts at base `0809ebc3` and at HEAD. Also `summary.md`'s "Kept apart" bullet.

3. **MEDIUM, scope**, `internal/loomcli/landlocally_integration_test.go:250-281` and `internal/loomcli/lintfamily_integration_test.go:240-283`. G2 is only partly built: two dropped behaviours are neither re-asserted nor named in the description.
   - **Local landing:** Finalize itself merging a run on top of the first landing's owed, unpushed tip after a transient stop is no longer asserted. The old step asserted `landings[1].Tip == primeHead()` after Finalize merged two. The new step merges two through the test's own `f.merge` before the stop, so only the record-its-head path runs. The summary says only "One run lands through the transient stop and the resume, in place of two runs." Base: `landlocally_integration_test.go`, old steps `AnUnreachableOriginIsATransientStop…` and `AResumeOverAParentHoldingTheWorkRecordsItsHead`.
   - **Lint-tiers:** the verb's worktree-form pass on a clean committed tree (exit 0, ok true) went with the dropped `ACleanTreeSucceedsAndBaseLintsTheCommittedBreak` row. The summary names only the `--base` half of that row. `TestLint_ChangedTestFiles` in `internal/tierlint/lint_integration_test.go:48-120` has no clean-tree row, and it is not the verb in any case.

Tool calls:
1. `git grep` counts of `func Test` and `tiergate.Require(t, [12])` in `internal/loomcli` at base and HEAD, because my context held no test-count figure to judge G1's "a few broad flow tests" by.

I created no throwaway repositories.
