```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: I traced each change in the diff to the Goal points of the amended board entry. The decision record has no `Added after Discussion` entries.

## Per change → decision

1. **New broad flow tests** trace to Goal "D7's remaining flow tests".
   - `broadsync_test.go`: pull fast-forward and rewrite, push success and rejection rows, commit scoped.
   - `broadreconcile_test.go`: reconcile local and against origin, clone fresh and adopting.
   - `broadmerge_test.go`: merge landing and handover, takeover.
2. **`TestDestructionGate_RefusesOrActsPerCheck`** (`broadguards_test.go`) traces to Goal "the destruction gate's four checks as one table-driven test through the exported verbs that destroy".
3. **`TestRequiredSeams_RefuseAVerbBeforeItActs`** (`broadguards_test.go`) traces to D7's list item "a required seam left unsupplied". No test of it existed before this part, so the Goal's "every other engine test" deletion does not reach it.
4. **Per-call trace2 rig** traces to Goal "per-verb-call `GIT_TRACE2_EVENT` directory, set for that call alone … off otherwise".
   - `traced`, `tracedErr`, `setEnvForCall` and `countingRunRootEnv` in `broadrig_test.go`.
   - The `traced` wrapping in `broadflows_test.go` and `broadlocks_test.go`.
5. **Rig header doc** (`broadrig_test.go:1-13`) traces to Goal "Exports: the counting-run switch … documented in the rig". The `doc.go` pointer to it is forced by the same point.
6. **Deletion of every other engine test file**, plus the `export_test.go` shrink and the `testmain_test.go` stand-in removal, traces to Goal "deletion of every other engine test but `TestEngineTests_StayWithinTheBuilderCallCap` and `TestBuilderCalls`".
7. **`builderCallCap = 63`** traces to Goal "`builderCallCap` set to the measured total". My grep count of `hubforge.`/`gitkit.` calls, `HermeticGitEnv` excluded, gives 63, so it matches.
8. **Edits forced by the deletion:**
   - The `broadlocks_test.go` rewrite off `newMergePairFixture`, a deleted fixture.
   - The removal of the `cmd/lym/cwdmutation_test.go` subject and watch entry for the deleted `coalesce_integration_test.go`.
   - The `docs/overview.md` and `doc.go` test-layout text, which named the deleted live-state harness.
   - The `tools/sandbox/SANDBOX-FABRIC-SUITE.md` line, which named a deleted helper.
9. **Commit 87376e474** (anchored commit leaves the records side clean) traces to the Goal's "commit of records, scoped".
10. **Commit ebe3e0400** (comment line breaks) is forced by the new files' comment lint.
11. **No engine production file changes**: `doc.go` is the only non-test file in the diffstat. This is consistent with Goal "This part's landing commit is D1's before side".

No change traces to no decision.

## Per decision → changes

- **Remaining flow tests**: change 1, with one partial gap (finding 1).
- **Destruction gate table**: change 2.
- **Per-call trace2 directories**: change 4.
- **Counting-run switch documented in the rig**: change 5.
- **Deletion and cap**: changes 6 and 7.
- **D1's before side**: change 11.
- **D7's required seam item**: change 3.

## Findings

1. **MEDIUM · scope · `internal/fabricengine/broadsync_test.go:283-448`.** The Goal's "push, success and the rejection classes" is only partly built.
   - `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection` has rows for five classes: not_fast_forward, other, transport, rewound and deferred.
   - Three classes that `PushPairAnchored` can produce get no row:
     - `PushFailureTeardownLock`, recorded on a positive lock wait that runs out (`internal/fabricengine/pushanchored.go:211,411-425`).
     - `PushFailureAnchorChange` (`internal/fabriccore/pushside.go:474`).
     - `PushFailureGone` (`internal/fabriccore/pushside.go:430`).
   - The class list is at `internal/fabriclayout/pushtypes.go:17-42`.
   - The change description's claim of "one row per rejection class" (`_lym/landing/summary.md`) is therefore not borne out.
   - Fix: add one row each for gone (origin deleted the branch), teardown_lock (hold the pair's teardown lock with a positive `LockWait`) and anchor_change (origin's records branch carries another anchor marker). Each row asserts the class, the failed-push record and the owed state. If a class is deliberately left out, correct the summary's claim.

## Tool calls

- Grep count of `hubforge.`/`gitkit.` builder calls in the engine test files, to check that `builderCallCap` equals the measured total. My context did not hold the count.
- `internal/fabriclayout/pushtypes.go` push-class constants, plus a grep of their producers in fabricengine and fabriccore, to check the "each rejection class" coverage. My context did not hold the class list.

I created no throwaway repositories.
