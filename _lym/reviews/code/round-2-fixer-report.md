---
dispositions:
  - id: F1
    disposition: deferred
    reason: "Partly cut, the net shrink is not reached: fabric's test code still grows by a net 162 lines (324 at review). I found no further cut that keeps every engine read, error mapping, mutation entry and effect pinned and every core row the acceptance criteria require, so releasing this part from the shrink, or giving up some of those, is the parent's call."
---

# Fixer report, code round 2

F1, the only finding, is deferred after a further cut in `829c80027`.
Tier0 and tier1 over `internal/fabriccore` and `internal/fabricengine` passed on that tree.

## Changes

- **F1, partial** (`829c80027`):
  - Five `TestRecordsReplay` subtests are deleted: the `Weft` conflict and dirty cases and the whole `Bolt` group.
    The commit message names what holds each rule and carries one `Loosened-Check` trailer per deleted case.
    The plan names these cases as staying; the added entry on test cuts outweighs it, as the finding's choice (a) says.
  - `TestPull_WeftDivergedWarpAdvancesCleanly`'s both-sides subtest now asserts a clean weft tree.
  - Five verdict loops in `internal/fabriccore` are one helper, `checkVerdicts`.
    The `BoltPullVerdict` loop stays: it compares errors with `==`, and the helper's `reflect.DeepEqual` would loosen that.
    The loops in `codetipsettle_test.go` and `reconcile_test.go` do not fit the helper's signature.
  - The snapshot builders are not folded: a shared one would save only a few lines.

### Red checks

Each ran with the code broken, showed as failed, and the code was then restored.

- Pull, replay, hub pull, fast-forward and parent-tips verdict rows, with each verdict function returning a fixed value:
  the rows failed.
- Cherry-pick restore removed: the both-sides subtest (moved weft head, dirty tree) and the Bolt diverged subtests failed.
- Dirty refusal no longer mapped to `ErrReplayDirty`: the uncommitted-change subtest and the Bolt dirty skip failed.
- Cherry-pick skipped: `TestBoltReplayers`' cherry-pick subtest and the unrelated-path subtest failed.
- No commit read as a seed commit: `TestBolt_PushRecorded_DropsSeedCommitsOnRebaseConflict`'s dropped-seed subtest failed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, the `BoltPullVerdict` loop left unfolded with no reason given: fixed, the reason is under Changes.
- fix-proposal: no findings.
- fix-affected-set, LOW, the same loop: fixed, one change with the item above.

## Disputed

None.

## Deferred

### F1: fabric's test code still grows

Measured with `git diff --numstat 42dbd22ee6018b107339fca2881c9ffb8da5d901..HEAD` over the test files:

| Package | Added | Deleted | Net |
| --- | --- | --- | --- |
| `internal/fabricengine` | 496 | 1717 | -1221 |
| `internal/fabriccore` | 1315 | 0 | +1315 |
| `internal/fabriccli` | 68 | 0 | +68 |
| total | 1879 | 1717 | +162 |

What blocks the rest, judged by reading the tests, not by breaking code for each:

- `TestFastForwardPair_RefusalsLeavePairUnmovedWithNilError` pins the merge-record, dirty and ancestry reads.
- `TestPullHub_UnreadableBeamRecordStopsOnlyThatBeam` pins the beam record read.
- The remaining pull cases in `pull_integration_test.go` pin the anchor and reflog reads and the error mappings.
- The parent-tips file's range reads, such as `TestFabric_DiffSize`, have no core row.
- The `internal/fabriccore` rows are the refusals, verdicts, phase requests and action order the acceptance criteria require.
- The `internal/fabriccli` lines test the required-seam installer.

I did not read the engine's reconcile test files whole this round, so I make no claim that they hold no duplicate.

Choices for the parent, neither taken here:

- Accept the growth for this part.
- Order further engine tests cut although they pin a read or a mapping no other test holds.

## Rulings

None.
