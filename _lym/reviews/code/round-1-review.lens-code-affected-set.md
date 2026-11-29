```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered**

1. **New `shedrun` stop record file, its lock and its relative path.**
   - Set: loom's `statusCommitPathspec`, batten's `battenRunCommitPaths`, their tests and the `shedrun` package doc. All are covered.
   - The lock goes through `lock.TrackedFileLockPath`, so it meets PATTERN-lym-files. Covered.
   - The record is written and read through `internal/state`, so it meets PATTERN-tolerant-records. Covered.
2. **New `SettleRecord` fields `stop_id`, `class` and `history_index`.**
   - Set: the settle-record readers in `arbiterstop/holdreading.go:93`, `pairteardown/runread.go:187`, `battencli/wire.go:1338`, `battencli/cancelcmd.go:471` and `reportengine/timingstops.go:74`.
   - All of them decode tolerantly, so the new fields are covered.
3. **New settle action `opened`.**
   - Set: every reader that matches settle records by key, action or settler. `reportengine` is not covered (F1).
   - The driver's own `attemptClosed`, `repairCount` and `handedOver` ignore the new action. Covered.
4. **`HistoryEntry` embeds `HaltFacts`, and `RecordHaltFacts` writes it.**
   - Set: the `Status` ownership doc (updated), `appendOrFold` (clears the facts) and the seeds that build an empty `HistoryEntry{}` slice (unaffected).
   - The struct stays comparable. Covered.
5. **Every hand-back notice gains the `; class: …; settle: …; halts_at_row: …; halt: …` stamp.**
   - loom sends notices through `NotifyParentHalt`, which then adds `; autonomy:`. Covered.
   - batten sends them through `battenHandBackNotice`. Not covered (F2).
6. **New `Deps` fields `StopRecord`, `Autonomy` and `RecordHalt`.**
   - Only `loomcli/drivewiring.go` and `battencli/drive.go` build a `sheddriver.Deps` literal, and both are wired. Covered.
   - The autonomy slug matches the notice stamp's source in loom (`location.WorktreeName`, the same as `NotifyParentHalt`'s `pair.WorktreeName`). Covered.
7. **New `ArbiterSeam.BudgetEscalation` field.** loom wires it and batten leaves it nil. Covered.
8. **`sheddriver` imports `stopclass`.** The `seam_enforcement_test.go` allowlist is updated. Covered.
9. **Rule documents.**
   - No PATTERN entry or `pattern/` background names the settle-record fields, the stop record or the notice stamps, and no stencil changed. Nothing is left stale.
   - No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.
10. **Docs.** `docs/research/loom/lym-state-map-2026-11-15.md` lists the run's files but is a dated research snapshot, so it is exempt.

**Findings**

- **F1.** Severity LOW, class `consistency`.
  - Location: `internal/reportengine/timingstops.go:195-230` and `:306-312`.
  - Summary: the new `opened` settle record is matched to the stop as if it were the stop's settle record.
  - `matchChildRecords` takes the first record naming the producer and state at the greatest history length. A note-only stop takes the earliest such record.
  - `openFoundStop` writes `opened` (settler `go-rule`) before any re-step or hand-back record of that stop key, so the report reads the `opened` record.
  - `settlerOf` then finds neither a `go-rule` restep nor a tackler restep. A stop lym re-stepped after a restart is therefore no longer reported as settled by shed.
  - The diff leaves this reader untouched.
  - Evidence: `internal/sheddriver/stopidentity.go:631` (`d.settle(... SettleOpened ...)`), `internal/reportengine/timingstops.go:206-215` and `:226-233`.
- **F2.** Severity MEDIUM, class `design`.
  - Location: `internal/battencli/drive.go:243-250` and `internal/battenshed/rownotice.go:134-158`.
  - Summary: batten's hand-back notice loses D7's four stamps.
  - At the `Land` and `Worktree-Teardown` rows, `battenHandBackNotice` ignores the stamped line. `RowStopNotice` builds its own line from the reason and the report path, so landing-class halts reach the orch with no `class:`, `settle:`, `halts_at_row:` or `halt:`.
  - At every other row, `HandBackNotice` drops a notice when its marker for that history length already exists. A second failed stop with no history entry has the same history length as the first, so its new `halt:` key and possible `settle: operator` never reach the orch.
  - The board entry asks that every hand-back carry the four facts on its notice.
  - Evidence: `drive.go:248` (`RowStopNotice(..., stop.Reason, reportPath, ...)`, the line is not passed) and `rownotice.go:150-152` (the history-length marker dedup).

**Tool calls**

1. Grep for `sheddriver.Deps` literals, `; autonomy:` stamp writers, docs that name the settle records, and `HistoryEntry` equality. The manifest lacked the set of callers and readers.
2. Grep for the settle-record path's users, `battenHandBackNotice` and `NotifyParentHalt`. The manifest lacked the readers outside the driver and the notice senders.
3. Read batten's `HandBackNotice` and `RowStopNotice`, and the head of `reportengine`'s `readSettles`. The manifest lacked how batten's notices handle the line and how the timing report reads records.
4. Grep `reportengine/timingstops.go` for its matching and the other packages for settle-action constants. The manifest lacked how the timing report matches records.
5. Read `matchChildRecords` and `namesStop`. The manifest lacked the matching rule F1 rests on.
6. Read `settlerOf`. The manifest lacked how the matched record's settler is used.
