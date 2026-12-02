```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each signature, message, field or behaviour the diff changes, find what calls, reads or asserts it, and flag any member the diff leaves wrong.

**Per change, the set found:**

- **`originTargets` → `fabriccore.ChooseOriginTargets`, `OriginTarget`, `TrackedOriginTargets`.** Callers are `originjudge.go` `readTargets`, `readOriginHeads`, `fetchMoved`, `readBranches`; `originreconcilemoves.go` `originMover` and `readOriginEnded`; `originreconcile.go` `readOriginOwners`; `destroy.go` `DropLocal`. All are updated to the exported fields, so they are covered.
  - The no-pair message is now a `*fabriccore.Refusal`, and the `fabricengine:` prefix is gone. `boardengine/originreconcile_integration_test.go:733` still asserts its text with `strings.Contains`, so it is not covered (finding 1).
  - `battencli/owner.go:249` only describes the refusal in prose and stays true, so it is covered.
  - In `DropLocal`, the refusal now classes as `OutcomeRefused` through `executor.go` `outcomeClassOf` when the takeover's drop-local runner sees it. `fabriccore/action.go` `lastFailed` treats both classes alike, and `takeoverwrite.go` returns `run.last` unchanged. Behaviour is the same, so it is covered.
- **`samePath` → `fabriccore.SamePath`.** `addadopt.go` and `addadoptonly.go` are updated. The remaining `samePath` names belong to `lymcwd`, `heddlecli` and the `fabricengine/doc.go:695` mention of `lymcwd.samePath`, which are different functions. Covered.
- **`branchStopWayForward` / `BranchStopReads` / changed `BranchStopWayForward`.** Callers are `originreconcile.go:393` and `originreconcilemoves.go:426,450`, through the engine wrapper only. The existing `failedpush_test.go` rows still call the core function with stopping states. Covered.
- **Sibling census (`NamesWiredInSiblings`, `ScratchHeldBySibling`, `SiblingCensus`).**
  - `junction.go` `unseedGitExclude` now passes a `map[string]bool` to `ExcludeLinesToStrip`, whose parameter is still `sameAnchor` (`excludelines.go:105-107`). The doc there stays accurate.
  - `scratchlink.go:121` is the caller of `scratchLinkedInSibling`, and its signature is unchanged.
  - Covered.
- **Seed push (`SeedPushMayHaveLanded`, `JudgeUnansweredSeedPush`).** The only callers are the two sites in `pushCloneSeed`. `seedPushCause` still sees `ErrLeaseRejected` through `%w` for a lost board lease.
  - `fabricengine/doc.go:631-650` describes the withdrawal flow, which still matches.
  - `docs/research/hardener-works-study.md:107` names the removed `seedPushOutcomeUnknown`. That study is a point-in-time record, which the measurement-report exception covers, so it is not flagged.
  - Covered.
- **`WarpBindingFacts` drops `Normalized*` and `*Transport` and gains `OriginError`.** A repo-wide search finds no other readers. Covered.
- **`FieldSweepMigrated` added, and `FieldSweepMarker` is no longer read twice.** The engine `read` switch (`fabricengine/reconcile.go:104-107`), the core rule and `reconcile_test.go` are updated, and no other field list exists. Covered.
- **`ReconcilePairFacts.CommittedMarkerError` added.** The only writer is engine `readMarker`; the reader is core `settleReconcileMarker`. Covered.
- **`checkJunctionHealth` → `fabriccore.JudgeWarpJunctions`.** Callers are `fabric.go:170`, `status.go:107` and `reconcile.go:190`. The signature and output strings are unchanged. Covered.
- **`weftPathspecFilter` and `siblingDirtOutsideRecords`.** Callers are `recordsgit.go:201` and `remove.go:365`. Signatures and outputs are unchanged. Covered.
- **`fabriccore/doc.go`.** Its new paragraphs describe the added rules. `fabricengine/doc.go` describes none of the moved functions by name. Covered.
- **Commit messages.** The range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed. The claim "Its exported API is unchanged" holds for `internal/fabricengine`. Covered.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to check.

**Findings:**

1. **MEDIUM · consistency** · `internal/boardengine/originreconcile_integration_test.go:733`
   - The diff changes the run-scope no-pair error from a plain `fmt.Errorf` with the `fabricengine:` prefix to a `*fabriccore.Refusal` with new wording.
   - The test outside fabric still asserts the message text with `strings.Contains(err.Error(), "no pair worktree")`.
   - D8 says such a test changes to assert the error type: here `errors.As(err, &*fabriccore.Refusal)`.
   - Evidence: `internal/fabriccore/origintargets.go:86-89` (piece 001, lines 429-432) and `internal/fabricengine/originreconcile.go` (piece 003, line 587, `return ..., choice.Refusal`).

No throwaway repositories were created.

Tool calls:
1. Grep for references to the removed symbols and fields, the sweep-field lists, the `battencli` comment and the `boardengine` assertion. The manifest named that test line but did not show it, and had not searched docs or other packages.
2. Grep of `fabricengine/doc.go` and the research study, to check whether package docs describe the moved rules. The manifest had not read either file.
