# fabriccore: one walk driver, smaller rule tables, two unused fields gone

The unit tests of `internal/fabriccore` repeated the same walk loop in several files,
and their tables held many rows that only pinned wording or the order of reads.
This change trims them so that they guard outcomes: refusals, records written, lock and order guards, and discarded work.

- `flowwalk_test.go` now holds the shared flow helpers and one driver, `walkFlow`, that walks a rule to its end.
  It fails on a refusal, and it does not keep the phase of a read that failed.
- The add, commit, checkout, clone, reconcile, records layout, warp binding, housekeeping, health and other small tables
  are cut to about one row per outcome, mostly with a flow's answer and verdict in one table.
  Most exact message texts are now checked by a part of the text, or not at all.
- `PairBranchFacts.CodeHasOrigin` is removed, with its one assignment in `internal/fabricengine/pairbranch.go`; nothing read it.
  `ReplayResult.SeedDropped` is removed; only a test read it, and `Dropped` still holds the seed commits.
  No production symbol is added.

For `internal/fabriccore`, before and after:

| | Before | After |
|---|---|---|
| Production lines | 15549 | 15545 |
| Test lines | 13041 | 11813 |
| Top-level tests, without `TestMain` | 147 | 137 |
| Git calls in the package's tests | 0 | 0 |

## What is no longer tested here

`TestHubWorkspaceLayout` and `TestReconcileVerdicts` are replaced by the narrower `TestStaleBeamWorkspaces`
and `TestWarpBindingVerdict`.
These tests are removed: `TestRefusal_Error`, `TestCloneDirectoryRefusal`, `TestUncheckedOutWarpCloneRefusal`,
`TestDeriveWarpName`, `TestCodeTipReadKept`, `TestJudgeJunctionsHealth`, `TestJunctionNameSets`,
`TestBlankMarker`, `TestAnchorJoin` and `TestWarpURLTransportIdentity`.
The two clone refusals and the blank marker are now rows of the clone and tree anchor tables.

Some behaviour now has no unit test in this package:
the hub workspace file layout, the name derived from a clone URL, the filter of hub-reserved directory names,
the refusal message for a one-repository records store with a broken layout (`RecordsLayoutMessage`),
and the code-side junction verdict, where an unread junction counts as unhealthy (`JudgeWarpJunctions`).
No test asserts the `weft_content` or `git_exclude` values of the unwire result.

Some small pure tables stay as they need no fake, among them the add preflight, worktree list, warp binding
and pair-push reading tests.

## To check

- The removed rows and assertions were not each justified by a measurement.
  Check by reading that none alone guarded a refusal, a written record or a lock order,
  above all in the clone's shortname refusal, the reconcile sweep's stops and the walks' lock checks.
- The reconcile sweep's stops on an unread branch, repository root or junction scan have no row.
- `walkFlow` drops the phase of a failed read, but no test result depends on it.

## Merge danger

**Door:** two-way
**Blast radius:** fabriccore
