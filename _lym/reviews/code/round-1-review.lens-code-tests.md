```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens — for each behaviour the diff adds or changes, name the test row that fails if it breaks.

## Behaviour → pinning test

| Behaviour | Pinned by |
|---|---|
| Takeover decoder answers, status-lock adapter | `TestInstallRequiredSeams` |
| `ReadUpstreamTakeover`, `TakeOverRun` and push refusals on unset seams | `TestInstallRequiredSeams`, `TestTakeOverFlows` |
| Takeover and takeover-entry JSON keys; status file bytes | `TestTakeoverEntry_DeclaresShedsTakeoverKeys`, `TestTakeOverRun_KeepsTheStatusFileBytes` |
| Takeover judgement and slug list | `TestJudgeTakeover`, `TestTakeoverSlugs`, shed `TestRejectedRecordsPush_ReadsTheTakeover` |
| `OriginParentRunStatus` bytes and `at` | shed `TestOriginParentRunStatus_ReadsTheTakeover`, `TestOriginRunStatus` |
| `adoptcli` and `pairteardown` parse error `parse <at>`; `OriginBattenStatus` `at` | **none** (F2) |
| Takeover order, retry, exhausted retry, replay conflict, held lock | `TestTakeOverFlows`, `TestTakeOverRun` |
| Takeover engine errors: archive wrap, missing record, non-rejection give-up | core verdict rows only (F4) |
| Hand-over order, notice, mark, verdict flags | `TestHandOverFlows`, `TestHandOverTips` |
| `handOverError` wording and wrapping | refused-tag-push row only (F3) |
| Records replay skip of a marker commit | core rule only; engine wiring **none** (F1) |
| Replay change verdicts and conflict text | `TestIntegrateRules`, `TestIntegrateWeft` conflict row |
| Task patch skip list, merge-in-only walk | `TestSkippedPath`, `TestJudgeMergeInOnly`, kept git rows |
| Discard both halves, tags, job, verdict | `TestDiscardFlows`, `TestDiscardTaskBranch` |
| Merge reasons, record, source pick, sync, conclude checks, path map | `TestMergeReasons`, `TestMergeRecord`, `TestMergeSourceAndSync`, `TestConcludeRules`, `TestUnifyConflictPaths` |
| Merge and merge-in flows, verdicts, mutations | `TestMergeFlows`, `TestMerge_Snapshot`, `TestMergeInAt_…`, lock-wait tests |
| Failed merge start: error and record cleanup through the engine | core rows only (F5) |
| `--no-ff` start runner | core rows only (F7) |
| Lifecycle flows and refusals | `TestMergeLifecycleFlows`, `TestMergeLifecycle_Snapshot`, kept git tests |
| Refused continue returns the still-conflicted paths | **none** through the engine (F6) |
| Mid-merge answers | `TestJudgeMidMerge`, `TestMidMerge_*`, `TestMergeStateActive` |

## Findings

**F1 — MEDIUM, design.** `internal/fabricengine/integrateweft.go` (`replay`), `internal/fabricengine/integrateweft_integration_test.go`
- The deleted subtest "A local commit that changed the marker is skipped" was the only engine assertion found that a local anchor-marker commit lands in `Skipped` and the upstream marker survives.
- `TestIntegrateRules` passes its own marker `".marker"`, so replacing `lymcwd.AnchorFileName` in the `IntegrateSkipsCommit` call, or dropping the call's effect on `Skipped`, fails no kept row. The kept re-anchored row asserts `len(got.Skipped) == 0`.
- Commit a2ae4703a also carries no `Loosened-Check:` trailer for the removed assertions.
- Evidence: diff piece 013, `integrateweft_integration_test.go` hunk at @@ -149; my grep of the remaining rows shows only upstream marker commits (line 156).

**F2 — MEDIUM, design.** `internal/pairteardown/handover.go` (`readOriginBattenStatus`), `internal/adoptcli/deps.go` (`OriginRun`)
- The new decode and `parse <at>: …` wrap has no test in either package, and no test asserts the `at` string `OriginBattenStatus` returns.
- The added entry "Origin record readers return the tree path so the printed parse error stays" exists to keep that text, and nothing fails if it changes or the parse error is swallowed.
- Evidence: grep of `pairteardown` and `adoptcli` tests for the message found no hit; only `adoptcli/check_test.go:396`, a local record.

**F3 — MEDIUM, design.** `internal/fabricengine/handover.go` (`handOverError`)
- This new mapping turns `HandOverVerdict` flags into the returned error. Only the archive-failed branch has an engine row.
- Not covered: a lost lease (`errors.Is(actionErr, gitrepo.ErrLeaseRejected)` replaces the error with the way-forward text), a non-lease error passing through as it is, a failed create with its way forward, and a failed delete or move back.
- `TestHandOverFlows` pins the flags, not the composed text or wrapping.
- Evidence: diff piece 012; grep for "moved during the hand-over" and "given-up tip" finds no engine assertion on an error.

**F4 — LOW, design.** `internal/fabricengine/takeoverwrite.go` (`runTakeOver`, `takeoverLanding.result`)
- No engine row reaches three new error compositions:
  - the `ErrArchiveFailed: pair <slug>: archive the <side> tip` wrap;
  - the missing-status-record stop returned as `errors.New(stop)`;
  - the give-up for a push failure that is no rejection.
- Evidence: `takeoverrun_integration_test.go` holds no `ErrArchiveFailed` and no "holds no status record".

**F5 — MEDIUM, design.** `internal/fabricengine/merge.go` (`runMerge`, `ActionMergeStart` runner)
- No test drives a failed `MergeStart` through the engine.
- Nothing pins the new selection logic: `run.startErr` wrapped as "merge attempt failed", the reset and record delete actually running, or a failed reset returning its own error with the record kept.
- Core rows pin only the action list.
- Evidence: no `_test.go` in `internal/` contains "merge attempt failed". I searched by message, not by fixture.

**F6 — LOW, design.** `internal/fabricengine/mergelifecycle.go` (`MergeContinue`, `FieldMergeRemaining`)
- No test asserts that a refused continue returns the unmerged paths in `Conflicts`. Dropping `outcome.Conflicts` still passes, since `finalizeMergeResult` fills `[]`.
- `TestMergeCrucible_ConflictsIsEmptyNeverNil` checks only non-nil. The CLI scenario checks only the reason string. `envelope_test.go:192` feeds its own list.
- The deleted `TestMergeContinue_UnresolvedConflictsRefuse` did not assert the list either.

**F7 — LOW, design.** `internal/fabricengine/merge.go` (`ActionMergeStart` runner)
- No engine test passes `NoFastForward: true`, so swapping or removing the `MergeStartNoFastForward` branch passes. The only other assertion, `landingshed/finalize_test.go:232`, runs against a fake merger.

**F8 — LOW, design.** `internal/fabricengine/mergelifecycle_integration_test.go` (`TestMergeLifecycle_Snapshot`)
- The lifecycle seam test asserts phases and mutations but no snapshot fact: no record, conflicts, recorded-merge or landed facts.
- The acceptance criterion asks each seam test to assert the snapshot its phases read. The merge, takeover, hand-over and discard seam tests do.

**F9 — LOW, design (test economy).** `internal/fabricengine/mergelifecycle_integration_test.go` (`StageAndContinue`)
- Its "tracked edit in the merge commit" assertion duplicates `TestMergeStageTracked_EditLandsInMergeCommitAndUntrackedIsListed`.
- The commit message says the older test alone guards that rule. One of the two copies should go.

## Tool calls
1. Grep of test files for failed start, no-merge, continue conflicts, no-fast-forward and integrate marker rows — the manifest held no unchanged test files.
2. Grep for parse-error, takeover and hand-over error assertions — same reason.
3. Read `boardkit.InstallReplay`, the archived-on-remote gate and the discard tests — not in the manifest. No finding came of it.
4. Read CLI merge scenarios, no-fast-forward and skip assertions — unchanged tests outside the manifest.
5. Grep for assertions on continue's conflict list and the archive gate sites — to settle F6.
6. Read `envelope_test.go` and the gate sites — to confirm F6.
