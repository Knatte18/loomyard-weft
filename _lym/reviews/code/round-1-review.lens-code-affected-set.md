```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, covering what the diff forces outside the lines it touches.

**Per change: the set found, covered or not**

| Change | Set | Status |
|---|---|---|
| `remoteTeardownJob` and its kinds → `fabriccore.TeardownJob` | engine users, `taskbranchdiscard.go`, tests, `export_test.go`; JSON tags and pending record read by status, prune and batten cancel | covered |
| Failed-step wording and archive helpers deleted (`failedRemoteSteps`, `archiveWeftTip`, `pushLocalArchiveTags`, etc.) | Go, md and yaml references, `prune.go` header, `wantArchiveTag` comment | covered, except one test name that still spells a deleted function (F1) |
| `refuseDirtyWeftWorktree` → `siblingDirtOutsideRecords` | `livestate_verbs_test.go` comment, `remove_weftprobe_test.go` header and body | test function name keeps the old name (F1) |
| `setAsideWeftTip` caller moved to a rule action | its `hasBranch` parameter | left dead (F2) |
| `refusePrimeSlug`, `refuseWhenNothingRemains`, `RemoveRefusal` error types and texts | `destroy.go:1407`, `pendingteardown.go:92`, `PairParts` and battencli callers | covered |
| `deleteWeftBranch`, `removeSibling`, `unlandedReason` signatures; `what` string changed to "check leftover task branch on remote" | `checkUnlandedRemoteTip` puts `what` outside `Reason`, and only `Reason` is printed | covered |
| `primaryWeftBranch` error now `*fabriccore.Refusal` | `destroy.go:832` and `:851` only format it; the `errors.As` at `pushclassified.go:159` is on another path | covered |
| Prune, cleanup and cleanup-remote-warp functions moved or removed | comments in the livestate tests | stale line citations remain (F3) |
| Deleted tests and helpers | references outside `_lym`, `docs/benchmarks` and `docs/research` (those are measurement records) | covered |
| File headers of test files that lost rows | `handover`, `ownerarchive`, `prune_unowned`, `remove_finish`; production headers of `cleanup`, `remove`, `remoteleftover`, `cleanupremotewarp` | covered |
| `PATTERN.md` and `pattern/` | fabric-boundary (the D4 recorder clause is already in the background file), pair-remote, leaf-packages, test-only-code, code-conventions | covered; this round declares no PATTERN changes |
| `fabricengine/doc.go`, `fabriccore/doc.go` | additions the plan asks for | covered |
| Commit messages | no `Pattern-Departure:` trailers; no departure found that needs one | covered |
| Stencils | none changed | n/a |

**Findings**

- **F1. NIT, consistency.** Two surviving tests are still named after functions the diff removed.
  - `TestRefuseDirtyWeftWorktree_AbsentIsNotARefusal` (`internal/fabricengine/remove_weftprobe_test.go:~19`) now calls `siblingDirtOutsideRecords`.
  - `TestFailedRemoteSteps_RecordsTagPushNamesTheStoresDestination` (`internal/fabricengine/remoteteardown_namespace_integration_test.go:17`) now tests `archiveTagPushOf`.
  - The plan kept both tests, but neither name matches what it tests.

- **F2. NIT, consistency.** `internal/fabricengine/remove.go:593`: `setAsideWeftTip`'s `hasBranch` parameter is dead.
  - Its only caller passes the literal `true` (`remove.go:488`), because the rule lists the tag only when the sibling branch exists.
  - The `!hasBranch` branch and the doc sentence "A pair with no local weft branch has nothing to keep and returns an empty name" are unreachable.

- **F3. NIT, consistency.** `internal/fabricengine/livestate_verbs_test.go:542` cites `applyStalePairProtection (prune.go:206-224)`.
  - The diff rewrote that function, which is now at `prune.go:178-186`; the citation was close to right at base (213-224).
  - The `prune.go:264` citations (lines 255, 256 and 528) point at a gate now at `prune.go:216`. The `cleanup.go:283` citations (lines 218-221) point at a call now at `cleanup.go:428`. Both were already stale at base.
  - The fix is to drop the line numbers.

Outside my lens, one sentence: commits `a9fd17f9e`, `3c3b94250` and `4837d7fef` (cards 4–6) delete tests that existed at the base and carry no `Loosened-Check:` trailer, unlike cards 2, 3, 7 and 9.

**Tool calls**

1. Grep for deleted test and helper names, `refusePrimeSlug` and `file.go:line` citations: the manifest's search covered deleted production symbols only.
2. File headers of the touched test and production files, plus `checkUnlandedRemoteTip`: neither was in context.
3. Filtered the saved output of call 1: it was too large to show inline.
4. `refusePrimeSlug` callers and the base and head line positions behind the citations: not in context.
5. Uses of `fabriccore.Refusal` and callers of `primaryWeftBranch`: the changed error type's consumers were not in context.
6. Callers of the archive helpers, `setAsideWeftTip` and `refuseWhenNothingRemains`: their call sites were not in context.
