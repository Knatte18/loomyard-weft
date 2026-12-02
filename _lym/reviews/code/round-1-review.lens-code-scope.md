```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the board entry's goal points.

**Decisions.** The answer key is the decision record alone, and it has no `Added after Discussion` entries. The board entry's `## Goal` holds three points:
- **G1 Takes:** the typed reads, among them the seed-push `ls-remote` listing, and the rule sites listed by name.
- **G2 Delivers:** every D5 rule as fabriccore table rows; each refusal's wording and way forward as core data; the engine left reading facts and running actions; D8 and D9 bound the change.
- **G3 Exports:** the new snapshot fields and rule functions in `internal/fabriccore`.

**Per change:**
- **C1 — origin target selection.** `fabriccore/origintargets.go` (`ChooseOriginTargets`, `TrackedOriginTargets`, `OriginTarget`, `OriginTargetFacts`), `originTargets` rewritten in `fabricengine/originreconcile.go`, and the no-pair refusal as core data. Traces to G1 (`originTargets`), G2 and G3.
- **C1a — `originTarget` replaced by `fabriccore.OriginTarget`.** Field renames in `fabricengine/originjudge.go`, `originreconcilemoves.go` and `destroy.go` `DropLocal`. Forced by C1.
- **C1b — `samePath` moved to `fabriccore.SamePath`.** Callers in `addadopt.go` and `addadoptonly.go`. Forced by C1, since the core rule needs it.
- **C2 — pushed-path filter.** `fabriccore/weftpathspec.go` (`PlainPathspecEntries`, `FilterWeftPathspec`) and `recordsgit.go` `weftPathspecFilter`. Traces to G1 and G2.
- **C3 — sibling junction census.** `SiblingCensus`, `SiblingFacts` and `NamesWiredInSiblings` in `excludelines.go`; `junction.go` `namesWiredInSiblingWorktrees`; the `ExcludeLinesToStrip` call. Traces to G1 and G2.
- **C4 — scratch census.** `ScratchHeldBySibling` and `scratchlink.go` `scratchLinkedInSibling`. Traces to G1 and G2.
- **C5 — seed-push outcome.** `fabriccore/seedpush.go` and `destroy.go` (`seedPushFailureOf`, `settleUnansweredSeedPush`). Traces to G1 (`seedPushOutcomeUnknown`, `withdrawUnansweredSeedPush`, the ls-remote listed tip) and G2.
- **C6 — marker settling.** `FieldSweepMigrated`, `CommittedMarkerError`, `settleReconcileMarker`, and `readMarker`/`readMigrated` in `reconcile.go`. Traces to G1 (`settleWeftMarker`) and G2.
- **C7 — warp binding over raw URLs.** `WarpBindingFacts` and `WarpBindingVerdict` in core; `reconcileWarpBinding` in the engine. Traces to G1 and G2.
- **C8 — junction verdict.** `JudgeWarpJunctions` and `checkJunctionHealth`. Traces to G1 and G2.
- **C9 — sibling-dirty pathspec.** `SiblingDirtPathspec` and `remove.go` `siblingDirtOutsideRecords`. Traces to G1 and G2.
- **C10 — way-forward reads.** `BranchStopReads`, the `BranchStopWayForward` non-stop guard, and `originreconcile.go` `branchStopWayForward`. Traces to G1 and G2.
- **C11 — `fabriccore/doc.go` additions.** Forced by C1–C10.
- **C12 — new and changed fabriccore tests** (`origintargets_test`, `seedpush_test`, `weftpathspec_test`, `excludelines_test`, `health_test`, `removal_test`, `failedpush_test`, `reconcile_test`). Forced; the D5 acceptance criterion asks for tier0 rows.
- **C13 — fix commits `5932e5cb6` (comment line breaks) and `3d5461635` (Bolt directory name in a test).** Forced by C11 and C12.

**Per decision:**
- **G1:** built by C1–C10. Every listed rule site is changed.
- **G2:** built by C1–C10. The two residual engine choices below are the only partial gaps. The no-pair refusal and the seed-push kept-hub error are worded in core, and the engine adds no wording to either. D9 holds: no exported `internal/fabricengine` name or signature changes, and `internal/fabriccli` is untouched.
- **G3:** built by C1–C10 through the exported fact structs and rule functions, plus `FieldSweepMigrated` and `CommittedMarkerError` on the reconcile snapshot.

No change is unrequested scope. No commit carries a `Pattern-Departure:` trailer, and none is needed.

**Findings:**

1. **LOW · scope** — `internal/fabricengine/originreconcile.go:286-310` (`originTargets`). An unreadable detach marker is folded into "no marker" in the engine, so the choice that such a worktree is left out stays in the engine. The engine logs the read error and writes `branch = ""` into `DetachedBranches`. Whether a detached worktree whose marker cannot be read is left out or fails the reconcile is therefore an engine choice, and core cannot tell "no marker" from "unreadable marker". D5 and the acceptance criterion say "no engine file decides any of them". The other censuses in this diff carry the failure as a fact for core to judge (`SiblingFacts.AnchorError`, `WarpBindingFacts.OriginError`), so this one is inconsistent with them. Evidence: diff 003, `originreconcile.go` hunk lines 547–555; `fabriccore/origintargets.go:389-391` (doc of `DetachedBranches`). Fix: carry the marker read failure as its own fact and let `ChooseOriginTargets` decide to leave the worktree out.

2. **LOW · scope** — `internal/fabricengine/remove.go:900-905` (`siblingDirtOutsideRecords`). The choice that an absent records worktree refuses no removal stays in the engine. That choice is made from read state: the worktree is absent, "a half-present pair is what removal tears down". D5 names "the sibling-dirty refusal in `remove.go`" among the rules that move, but only the pathspec moved to `SiblingDirtPathspec`. Evidence: diff 004 `remove.go` hunk lines 180–187. Fix: read the worktree's presence as a fact and let core decide that an absent one has no refusing dirt. Alternatively, rule it a read fact and say so.

Tool calls: none. My context already held everything this lens needed. I created no throwaway repositories.
