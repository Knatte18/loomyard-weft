---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "The exported SettleOwedPush(boardPath) logs its own failure and returns nothing, instead of returning an error each caller logs as pushOwnerCommit did. The six callers would otherwise repeat one identical logger.Warn. The fabriccli sites are covered too: fabriccli already imports boardengine (internal/fabriccli/remove.go:215, anchor.go:264), and PATTERN-fabric-boundary exempts fabriccli from the import bar."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed sentence runs past the 120-character line limit, so it is split at a colon into two lines with the same content: An owed push is retried in the pusher with no record and no notice: one on an unreachable origin, a held teardown lock or a push lock still held after its bounded wait."
---

# Round 1 fixer-report

F1 is a `decision` finding and stays with the parent. This report leaves it out.

## Changes

Commit `772057144`, `boardengine: fix F2, F3, F4, F6`:

- **F2, fixed differently.**
  - `internal/boardengine/sync.go`: new exported `SettleOwedPush(boardPath)`, which logs a failure as a warning.
  - It is now called after a successful push in four more places:
    - `internal/configcli/hubwide.go`: `newHubCommit` and `reconcileDefaultLayer`.
    - `internal/fabriccli/shortname.go`: `runShortname`.
    - `internal/fabriccli/fabric.go`: the hub config heal.
  - `pushOwnerCommit` (`internal/boardengine/ownerset.go`) now calls `SettleOwedPush` and no longer has its own warning.
  - The `internal/boardengine/doc.go` paragraph and the change description now list every path that clears the owed push.
  - The clone's seed push needs no change, as the review says.
- **F3.**
  - `settleOwedPush` reads the ledger entry before the level checks.
  - The `pushledger.Update` callback keeps the entry when its `FirstOwed` or `LastAttempt` changed since that read.
  - The Design decisions bullet in the change description now says which writes the check covers.
- **F4.** `Sync` calls `SettleOwedPush` after a successful `syncBoard` and returns nil, so a ledger failure is only logged.
- **F6.**
  - The ledger seed and the "entry gone" assertion move into `stepSyncDirtyBoardCommitsAndPushes`.
  - `stepSyncLevelBoardClearsItsOwedLedgerEntry` and its scenario row are deleted.
  - The Tests section of the change description is updated to match.
  - Red-check: `TestSync_Scenario/DirtyBoard_CommitsAndPushes` failed with `SettleOwedPush` removed from `Sync`, at `sync_integration_test.go:187`. The ledger entry still stood after `Sync`. The call was then restored and `git diff` was empty.

Commit `418642a27`, `pattern: fix F7`: in `pattern/PATTERN-pair-remote.md`, the list of owed-push causes now names a push lock still held after its bounded wait. The line is split to stay under the length limit.

F5 is an edit to `_lym/landing/summary.md`, which is not committed because it is a run record: `**Blast radius:** board`. `lym loom validate-description` reports ok.

Gate:
- `lym gate test` on `./internal/boardengine`, `./internal/configcli` and `./internal/fabriccli`: tier0 passed 1474 of 1474, with 34 skipped; tier1 passed 1705 of 1705.
- `lym loom lint-comments --base 1769d680c` reports ok.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-code-consistency, LOW: the change description said `SettleOwedPush` runs after every board-checkout push except the clone seed, but the board pusher's own push does not call it. Fixed: the summary line now says it runs after every push made outside the board's pusher, which keeps its own entry. The validator reports ok.

## Disputed

None.

## Deferred

None.

## Rulings

None.
