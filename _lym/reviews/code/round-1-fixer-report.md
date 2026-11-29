---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "WriteTakeover was not moved: its one caller builds a shedengine.Status itself, so plantRunRecord sets status.Takeover before marshalling and needs no helper that rewrites a file. The kit and its inventory entries are gone as proposed."
  - id: F3
    disposition: fixed-differently
    reason: "The entry is written by the board's own writer, but from a second clone of the hub and marked done with SetStatusPushed. Writing through this hub's board, as proposed, leaves its local board already holding the done mark, so the row would no longer need the push to fetch the board."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## What changed

- F2: deleted `internal/testkit/takeoverkit`; `plantRunRecord` in `internal/pairteardown/handover_integration_test.go` sets the takeover on the status it marshals. Dropped the kit's row in `docs/research/no-fake-other-modules.md` and its section in `loom-landing.md`, and retargeted the `pairteardown` row there.
- F3: the shed row `ARunOriginEndedAndARunHandedOverAreBothSetAsideInOneReplay` seeds the entry with `UpsertTask` and marks it done with `SetStatusPushed` on a second clone's board. The review's unverified point, whether the write reaches origin, is settled by `SetStatusPushed`, which pushes before it returns.
- F4: the first `TestIntegrateWeft` row asserts a local marker commit lands in `Skipped`; `TrackedFileOfSkippedNameCounts` asserts a skipped untracked file stays out.
- F5: a row in `TestHandOverOwnedElsewhere` and the tail of `TestAdoptIntegration_SecondCloneTakesOver` empty the record on origin and assert the `parse <at>` text. `adoptcli/export_test.go` gained `ReadOriginRun` to reach the closure. An emptied file is used so that no record content is hand-written.
- F6: new tier0 table `TestHandOverError`; the continue refused before staging asserts its conflicts; two new `TestMerge_Snapshot` rows (no-fast-forward, untracked file in the way) rather than a changed existing test; one `TestTakeOverRun` row for the archive-failed wrap. The review's unverified point holds: an untracked file in the way makes the merge start fail, as the new row shows.
- F7: `TestMergeLifecycle_Snapshot` asserts the continue's and the abort's `Merge` facts.
- F8: deleted the stale row in `fabric-batten.md`.
- F9: deleted `ErrUnmergeableState`, its `mergeresolve` arm and both test rows, with `Loosened-Check` trailers; reworded the line of `tools/sandbox/SANDBOX-FABRIC-SUITE.md` that quoted its message.
- F10: moved `keepingLastError` to `executor.go`.
- Gate finding on line length: the comment above `TestResolve_MergeInError_StuckWithReasonNoAbort`, edited for F9, ran past 120 characters on one line. It is now one sentence per line.

`lym gate test --tier 0 --tier 1 --guards` passed over the changed packages, both after the finding fixes and after the self-check fixes. The first run covered `fabricengine`, `pairteardown`, `shedengine`, `adoptcli` and `mergeresolve`; the second covered `fabricengine`, `shedengine` and `adoptcli`.
After the line-length repair, `lym gate test --tier 0 --guards ./internal/mergeresolve` passed.

## Self-check

- fix-code-correctness, MEDIUM, F3 row no longer needs the board fetch: fixed as proposed (second clone).
- fix-proposal, MEDIUM, the same weakening: fixed as proposed, merged with the line above.
- fix-proposal, LOW, sandbox suite still quotes the deleted error: fixed as proposed.
- fix-consistency, LOW, `TestTakeOverRun` comment names one of two package variables: fixed as proposed.
- fix-consistency, LOW, `executor.go` header omits the moved wrapper: fixed as proposed.
- fix-consistency, LOW, F5 rows empty another module's record: disputed, every fix worse. `pattern/PATTERN-test-stand-ins.md:25` lets a test make another module's file unreadable since that writes no content; the alternatives are hand-writing garbled bytes, which that entry bars, or dropping the coverage F5 asks for.
- fix-consistency, LOW, adopt test comment omits the emptied-record read: fixed as proposed.
- fix-affected-set: no findings; it left F4 unchecked, having reached its tool-call cap.

## Disputed

None among the review's findings.

## Deferred

None.

## Rulings

None.
