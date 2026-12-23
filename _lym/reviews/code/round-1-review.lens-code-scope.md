```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the goal points and added decisions (code-scope lens).

The board entry T23 has no `## Goal` heading. I used its Takes, Delivers and Exports lines and its two "Changes to D2" additions as the goal points.

## Changes, and the decision each traces to

| Change | Traces to |
|---|---|
| New `TestCommand_PushAndSyncFlow`: `--parent`, live-pair adoption, unreachable-origin checkout and reconcile | G1 (Takes, D5 broad tests) |
| Same flow: bypass push, prime push, held teardown lock then push, sync spawn, pushes switched off, pathspec sync | G1. These are the push and sync part of the flow D5 names, and D2's risks P and W |
| Same flow: `add` over a local branch and over a leftover branch, `shortname`, `merge-stage` with no conflict | G5 (refusal judged per verb). It wins over D5's sentence that the `merge-stage` refusal "goes unreplaced" |
| `TestCommand_PullHub`: lock wait kept, cancelled wait dropped | G1 |
| `TestCommand_PullHub`: dirty-prime step kept | G5 |
| `TestCommand_Anchor`, `_CleanupRemoveScenario`, `_RemoveScenario`, `_CloneFlow` and `_HubWithoutItsBolt…` trimmed | G1, G2 |
| `TestAcquireBranchLock_…` loses two rows | G1; see finding 3 |
| `TestInstallRequiredSeams` moved to tier0: `Unfinished` | G1 |
| `TestInstallRequiredSeams`: unreadable status is not rewound | G4 (fifth risk) |
| Five scenario tests deleted, with their files | G2 |
| `beamHub`, `hubtemplates_integration_test.go`, `export_test.go` seams and `OnMadeDo` removed | Forced: only deleted tests used them (`PATTERN-test-only-code`) |
| Outcomes in three research reports and `docs/research/README.md` | Forced by the cut |

## Decisions, and the changes that build each

| Decision | Built by |
|---|---|
| G1: part F2, D5's broad tests and hub rows | The new flow and the trimmed kept tests |
| G2: "the other hub scenarios are gone" | The five deletions and the removed steps |
| G3: no production symbol added | Met. The only non-test-file edit is a removal in `internal/testkit/fabrickit/worktreeseam.go` |
| G4: fifth risk, a wrong record | Built for `Rewind` and `Unfinished`. **Not built** for findings 2 and 3 |
| G5: a refusal judged once per verb | Built for five refusals. **Not built** for finding 1 |
| Added entry "Approved; every part also waits for the fault study" | Process only, nothing to build |
| Added entry "Ten parts in place of fifteen" | Met: the diff holds F2 alone |

No change traces to nothing.

## Findings

1. **MEDIUM, `scope`, `internal/fabriccli/requiredseams_test.go:16`: unset-seam refusals were deleted for verbs that no named test drives.**
   - The board entry says to "name the kept test that drives the same refusal through the same verb" before deleting a refusal's test.
   - The deleted `requiredseams_integration_test.go` drove the refusal through `OriginRunStatus`, `OriginCodeTip`, `CoalescePushRequest`, `PushPairAnchored`, `TakeOverRun` and `ReadUpstreamTakeover`.
   - The named cover, `TestRequiredSeams_RefuseAVerbBeforeItActs` (`internal/fabricengine/broadguards_test.go:270-357`), drives only `UpstreamRunUnfinished`, `ReturnToPreviousTransition`, `Pull` and `Add`.
   - The `TestInstallRequiredSeams` trailer ("holds the refusals") and `_lym/landing/summary.md` ("holds the unset seams") therefore claim too much.
   - Fix: add the push and takeover verbs to that existing engine test, or name the kept test that drives each. Correct the claim in the description.
   - Not checked: whether a test outside the files I read drives those verbs with a seam unset. The deleted case of `ReconcileOrigin` reporting busy on the prime run lock has the same open question.

2. **MEDIUM, `scope`, `internal/fabriccli/anchor_integration_test.go:71`: the only check on a child's anchor record across its parent's move is gone, and nothing replaces it.**
   - The deleted subtest asserted three things: the child's committed marker stays `.`, the child's records commit lands at its own anchor, and the parent's marker stays `sub` after the child merges.
   - A wrong marker is a record written wrong. The first addition says a test that alone guards that "stays, or its assertion moves into a kept flow".
   - `_lym/landing/summary.md` admits it: "nothing holds the child's kept anchor". It names no risk judgment for dropping it.
   - Fix: in the pair-move subtest of `TestCommand_Anchor`, add a child before the move and assert its committed marker after it.

3. **LOW, `scope`, `internal/fabriccli/anchorqueue_integration_test.go:51`: the pruned-tracking-ref row is dropped, though it alone reached its branch in this table.**
   - `queueBackstop` treats `gitrepo.ErrRefNotFound` as "upstream lacks nothing" (`internal/fabriccli/anchordeps.go`, `UpstreamLacks`).
   - If that branch broke, a landing nobody owes would be written to the push ledger, which is a wrong record.
   - The description says the `CommitsTheParentDoesNotHold` row "has the same outcome". That row gets there through `ParentHolds`, so it never runs the pruned-ref branch.
   - Fix: restore the one row in the existing table.
   - The dropped missing-commit row is not a finding: a break there returns an error and keeps the mark.

## Tool calls

1. `lym board get` and the decision record's headings and added entries: my context held only a paraphrase.
2. Diff stat, commit message and `summary.md`: needed word for word to check the cover claims.
3. Diffs of the anchor, anchor-queue and remove-landing tests, and the old add-reconcile test: the deleted assertions were not in my context.
4. Diffs of the cleanup and hub-pull tests, and an outline of the old clean-hub test: same reason.
5. Decision record D2, D5 and D11: needed word for word.
6. One search for remaining cover of the deleted refusals and records. The output was cut to a preview, and I did not open the rest because the call limit was reached. The preview shows the engine flow holds the `cleanup` dry run (`internal/fabricengine/broadflows_test.go:760-767`), so I raise no finding on that deleted step.

I created no throwaway repository.
