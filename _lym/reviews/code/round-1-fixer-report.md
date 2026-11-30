---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Both requests are asserted to hold the second hub's Bolt checkout instead of to equal a one-element list, since the machine record under XDG_STATE_HOME is shared by the whole reedcli test binary. retileFlow is pinned too: a seam exists, the recorded Plasma session the window watch test already uses."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed sentence says each test pins a zone after the hub's own windows, which is false for the placement row: its apply order is w60, w1, the other hub's window ahead of the placed one. The description states each order as the tests assert it."
  - id: F7
    disposition: fixed
---

## What changed

- F1: the unreadable-record case records a hub through `hubregistry.Record` and makes the record unreadable with `permkit.Chmod`.
  It is skipped on Windows and as root, where mode 0o000 leaves the file readable.
  The commit carries a `Loosened-Check` line for that skip.
- F2: `TestPlacementRequest` asserts the other hub's checkout, and the new `TestRetileFlow_TellsTheOtherHubs` does so for `retileFlow`.
  `recordHub` is now a package-level test helper.
- F3: new row `TestFlow_Place/AnEntryAnotherHubWritesBeforeTheLockedQueryCounts`; `seedOtherHub` returns the Bolt checkout, and `writeOtherHub` writes to it.
- F4: rewrote the `Regrid` doc comment's opening sentence and its untouched case.
  A follow-up commit splits both into whole sentences, one per line, to meet the comment line rules.
- F5: the two `OtherBoltDirs` field docs now say those windows keep a zone in the grid built there, as two sentences to stay within the line limit.
  The same claim in `internal/reedcli/doc.go` is corrected too.
- F6: rewrote the Tests section of the change description and listed the added tests. `lym loom validate-description` passes.
- F7: a test empties `HOME`, `XDG_STATE_HOME` and `LOCALAPPDATA` and asserts no other hubs.

Self-check follow-ups:

- The F1 and F7 cases are now the rows of `TestOtherHubBoltDirs_ListsNoneAndWarnsWithoutARecord`, which also asserts each warning.
  `TestOtherHubBoltDirsIn` holds the live-hubs case alone.
- The other-hub rows of `TestFlow_Retile` and `TestFlow_Regrid` write the other hub's entries during the locked query.

`lym gate test --tier 0 --tier 1 ./internal/kwinplace ./internal/reedcli` passed after the self-check changes.
The later change is comment-only, in `internal/kwinplace/watch.go`, and tier 0 of `./internal/kwinplace` passed after it.

### Red-checks

Each test was run against broken code, failed, and the code was restored.

- `TestPlacementRequest` and `TestRetileFlow_TellsTheOtherHubs`: with the `OtherBoltDirs` lines removed, both got an empty list.
- `TestFlow_Place/AnEntryAnotherHubWritesBeforeTheLockedQueryCounts`: with the read moved ahead of the locked query, the grid had 1 column, not 2.
- `TestFlow_Retile/AnotherHubsWindowsKeepTheirZonesAndTakeRoom`: with the read moved ahead of the query, `t2` was retiled instead of reported full.
- `TestFlow_Regrid/AnotherHubsWindowKeepsItsZoneAfterTheOthers`: with the read moved ahead of the query, the grid had 1 column, not 2.
- `TestOtherHubBoltDirs_ListsNoneAndWarnsWithoutARecord`, both rows: with each error branch removed, the expected warning was missing.
  With each branch returning a non-empty list, the earlier form of the two cases failed too.

The read-position breaks moved each read ahead of the query while still under the lock.
The tests pin that the read follows the locked query's start, which any read before the lock would also violate.

## Self-check

- fix-code-correctness, LOW: the fallback tests stay green with their error branch deleted. Fixed.
- fix-consistency: no findings.
- fix-proposal, LOW: the F1 and F7 proposals assert only `nil`, which the code returns without the branch. Fixed, the same change as above.
- fix-affected-set, LOW: the read position is pinned for placement only, not retile or regrid. Fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
