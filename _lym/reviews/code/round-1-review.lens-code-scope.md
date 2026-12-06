```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the decision record and report scope findings.

**Decisions** (goal points under `## Goal`; the record has no `Added after Discussion` entries)
- G0 Package: tier1 at 12 s, target 5 s.
- G1 Move the package's decisions into I/O-free code and test them as tier0 table rows.
- G2 Keep few broad tests over one shared rig for what only a live rig shows.
- G3 Keep every behaviour the old tests pinned covered, at the cheapest tier that can show it.
- G4 Measure before and after, two runs each per tier, and give both in the change description.
- G5 Measurement calls: `--host local`, `-count=1`, one at a time. This is procedure; the diff can't show it.

**Changes → decisions**
- C1 `decide.go` (`walkOutcome`, `classifyCommitFailure`, `missingAccountLetters`, `primeTakesBeamMove`, `planBeamMove`) and its call sites in `walk.go`, `beamdefaults.go` and `accountletters.go` → G1.
- C2 `decide_test.go` tier0 tables → G1.
- C3 Tier0 temp-dir tests: `snapshot_test.go`, `reinterpret_test.go`, `beamdefaults_test.go`, and the `stamp_test.go` table that replaces the current-stamp tier1 walk → G3 (coverage moved to a cheaper tier).
- C4 Tier1 walks cut in `ensure_integration_test.go`, `ensure_crossmodule_integration_test.go` and `accountletters_integration_test.go` → G2 and G0.
- C5 New assertions in the kept tier1 flows → G3. These are the StaleWalk board-sync count, the pair-key move and no-notifier log in `TestEnsure_WithoutANotifierOrAWorkingSeam`, and the broken heddle store moved into `TestEnsure_MovesKeysAcrossModules`.
- C6 Removal of `afterRunSettingsCarrySave`, `EnsureFailingRunSettingsCarry` and the `carry_test.go` signature edits → forced by C4, since the failed-carry walk was the hook's only user.
- C7 Removal of `commitTemplate`, `assertLoomDefaultRecommitted`, `unpushedHubWide` and `moveUpstream`, and of the clear funcs of `markMergeRecord` and `markForeignMerge` → forced by C4.
- C8 Merging the mid-merge and uncommitted log lines in `beamdefaults.go:66-68` into one → forced by C1, since both holds now go through `primeTakesBeamMove`. The change description discloses it.
- C9 `docs/research/README.md` and the report preamble's outcome → forced by `PATTERN-research-preamble`, since the change acts on the study the Aim names.

**Decisions → changes**
- G0 → C4. The 5 s target is not reached; see F1.
- G1 → C1, C2.
- G2 → C4.
- G3 → C3, C5. Partly built; see F2.
- G4 → `_lym/landing/summary.md`, Measurements table: two runs each for tier0 and tier1, before and after. Built.
- G5 → nothing to trace in the diff.

**Findings**

F1
- severity: MEDIUM
- class: scope
- location: `_lym/landing/summary.md:51-68`
- summary: The goal point "tier1 12 s; target 5 s" is not met. After-runs are 11.73 s and 6.54 s, and the summary says so ("The 5 s target was not met in either after run"). The floor it names is the serial template build in `TestEnsure_WithoutANotifierOrAWorkingSeam` plus `TestEnsure_StaleWalk`, and the diff leaves that unaddressed.
- fix: Defer to the parent: accept the stated floor, or ask for the serial test's template build to come off the critical path.
- evidence: `_lym/discussion/decision-record.md:6`; `summary.md:54,67-68`.

F2
- severity: MEDIUM
- class: scope
- location: `internal/hubreconcile/ensure_integration_test.go:1076-1129` and `internal/hubreconcile/ensure_crossmodule_integration_test.go:593-657`
- summary: G3, "Keep every behaviour the old tests pinned covered", is only partly built. These dropped pins have no replacement at any tier:
  - A walk with a refusing worktree seam and no notifier still stamps the build. The old second walk asserted `assertStamped(true)`; the kept walk is stale by design.
  - A second walk after cross-module moves lands no board or pair commit. StaleWalk's second walk has no cross-module fixture: there is no tapestry or arras in `ensure_integration_test.go`.
  - A mid-merge prime leaves both beam files and gets no move commit. Only the pure `primeTakesBeamMove` row is left; the `MergeBlocked` read in `beamdefaults.go:50-64` is unpinned.
- fix: Fold each back as an assertion into a kept tier1 flow:
  - a stamped walk with the refusing seam installed;
  - a second Ensure in the cross-module flow;
  - a `MidMerge` row back in `TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove`.

  Or the parent rules these out of G3.
- evidence: removed hunks at `004-…part2.diff:333-338, 559-574` and `003-…part1.diff:619-656`; `ensure_integration_test.go` grep found no tapestry or arras.

No unrequested-scope finding: every change traces to a goal point or is forced by one.

Throwaway repositories created: none.

Tool calls: none.
