```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the decision that asks for it, and each decision to the changes that build it.

**Decisions, from the board entry's `## Goal` and the `Added after Discussion` entries**

- G0, Package/Aim: cut `internal/fabriccli` tier1 time from 40–54 s toward the 15 s target, the way the fabricengine rewrite did.
- G1, How 1: move the package's decisions into code that does no I/O, and test them as tier0 table rows.
- G2, How 2: keep few broad tests over one shared rig, for what only a live rig shows.
- G3, How 3: keep every behaviour the old tests pinned covered, at the cheapest tier that can show it.
- G4, How 4: measure before and after, two runs each, and give both in the change description.
- A1: grant of before and after measurement calls.
- A2: grant of correctness passes.

**Changes → decision**

- C1 `fabric.go`: `hubConfigHeal`, `outcome` and `reconcileReport` extracted from `runReconcile` → G1.
- C2 `merge_verbs.go`: `writeMergeEnvelope` returns the exit, `mergeInChecksInFlight` is extracted, and merge-stage calls `SetExit` once → G1. The single `SetExit` is forced by the new signature.
- C3 `verbdecisions_test.go`: `TestReconcileReport`, `TestWriteMergeEnvelope`, `TestWebsterInFlightWarnings` and `TestCloneDestination` → G1 and G3, as the tier0 home of the removed tier1 rows.
- C4 `cli_test.go`: hook failure rows and the second clone removed → G0/G2. The new `seam_warning` assertion and the board key folded into the reconcile step are relocated coverage → G3.
- C5 `hubmutation_integration_test.go`: push and unwire merged onto one pair, reconcile steps removed → G0/G2. The removals lean on C3 → G3.
- C6 `adoptremote_integration_test.go`: one checkout pair reused across steps → G2. The new assertions in `CheckoutForksWithoutOriginRemote` (an origin weft branch, HEAD ≠ origin tip) are forced by C6 itself: the reused pair's weft already carries origin's marker, so the old ls-files assertion no longer holds.
- C7 `mergescenario_integration_test.go`: one two-path conflict flow, a shared target pair, warning steps removed → G2. The removals lean on C3 → G3.
- C8 `hubpull_integration_test.go`: two tests merged over one hub, beam and second clone → G2.
- C9 `worktreeseam_integration_test.go`: engine-level pull, `CloneAndWire` and the healthy clone removed → G0/G2. The pull HEAD assertion replaces the engine assertion → G3.
- C10 `anchor_integration_test.go` and `cleanhub_integration_test.go`: the weft-sibling refusal moves into the moved pair, so no `backend` hub is built → G2/G3.
- C11 `docs/research/README.md` and `report.md`: preamble outcome and index entry updated. Forced by `PATTERN-research-preamble`, since the change acts on that study.
- C12 `_lym/landing/summary.md` times table → G4, carried out under A1/A2.

**Decision → changes**

- G0: C4, C5, C6, C7, C8, C9 and C10. One after run (27.4 s) misses the target; see F2.
- G1: C1, C2 and C3.
- G2: C5 through C10.
- G3: C3, C4, C9 and C10. Not fully built; see F1.
- G4: C12. Two runs at each tier, before and after.
- A1/A2: process grants that no diff hunk needs; C12 uses them.
- No change traces to no decision.

**Findings**

- **F1 — MEDIUM, scope.** `internal/fabriccli/fabric.go:733-748` (`runReconcile`, the `healFields` path). G3 is not fully built for this path. The removed `Reconcile_UnreachableBoardRemoteSkipsTheHeal` step pinned that a skipped heal followed by a failing strict config load exits non-zero, carries `hub_config_detail` naming the fetch on the error envelope, and leaves the configs absent. `TestReconcileReport`'s `ASkippedHealReportsWhyAndFailsNothing` row covers only `reconcileReport`. A search for `hub_config_detail` across the tests finds only `verbdecisions_test.go`, so nothing pins this path at any tier.
  Evidence: diff 004 lines 193-234 (the removed step); `fabric.go:734-748`; the `hub_config_detail` search results in my context.
- **F1b — LOW, scope.** `internal/fabriccli/merge_verbs.go:154-160` (merge-in `RunE`). G3 is partly built here. The removed `MergeIn_*` tier1 steps pinned that the merge-in verb prints the in-flight warning for state under the hub's own anchor. The tier0 rows pin `websterInFlightWarnings` over a constructed `Location`, and `writeMergeEnvelope` with the warnings passed in. They do not pin the `RunE` glue that resolves `loc()` and passes the warnings through, and no remaining test runs merge-in with implementer state present.
  Evidence: diff 005 lines 517-605 (removed steps); diff 004 lines 591-599 (the glue).
- **F2 — LOW, decision.** `_lym/landing/summary.md`, Times table. G0's 15 s tier1 target is met by one after run (9.9 s) and missed by the other (27.4 s). The summary says so and blames machine load. Whether that counts as meeting the target is the parent's call, so the fix is to defer to the parent, not to change the code.
  Evidence: the summary's Times table and the sentence "The 15 s target is met by one after run and missed by the other."

I made no tool calls and created no throwaway repositories.
