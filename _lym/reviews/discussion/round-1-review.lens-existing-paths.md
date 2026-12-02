```yaml
lens: existing-paths
outcome: reported
```

**existing-paths lens: paths traced, per decision**

- D5 `outsider_text` vs the board replay field table (`internal/boardengine/replay.go:191-192`, where an unknown key stays as origin holds it): survives, because D5 adds the field to the table as sticky.
- D5 `outsider_text` vs the upsert field allowlist (`internal/boardengine/store.go:635-639`, 1119): survives, because no upsert payload can set the field.
- D5 `outsider_text` vs an older build replaying its own commits: survives, because an older build never sets the mark, and an unknown key stays as origin holds it.
- D5 intake guard vs the existing `checkTaskCreation` call site (`internal/boardengine/board.go:191`): survives, because the new check sits beside it in the same write section.
- D8 event file vs the existing replayers' `Claims` (`internal/boardengine/replay.go:52-64`, `internal/heddleengine/replayer.go:27`): survives, because both match exact paths and neither claims the event file.
- D8 append under the board lock vs `boardCriticalSection` (`internal/boardengine/board.go:112-120`): survives, because D8 has a caller that already holds the lock append under it.
- D8 append vs `commitDirty` (`internal/boardengine/sync.go:70-86`): survives, because the pusher's commit picks up the line.
- **D8 uncommitted event line vs pulled writes:** breaks. `writePushed` → `PullThenCommitWritten` → `runPull` refuses to fast-forward a dirty Bolt. That path carries the landing done mark (`SetStatusPushed`), `SetAheadOf` and owner writes.
- **D8/D9 events vs board writes outside the board's write section:** breaks. `writePushed` and `CommitWritten` commit under fabric's own write lock (`internal/fabricengine/bolt.go:52-71`) and make no event. An append nested inside their write callback has no lock-holder rule.
- D6 dobby state vs a state rewrite or loss: survives. A lost seen set reads as "no seen set", so every bug note goes to the held set, which is the safe side.

## Findings

**1. MEDIUM, design, D8 (`_lym/discussion/decision-record.md:187-192`): an appended event line stays uncommitted until the pusher runs, and in that window it blocks every pulled board write.**
- `Bolt.Pull` and `PullThenCommitWritten` return a `dirty` skip when the fast-forward or replay fails (`internal/fabricengine/bolt.go:241-244`; `internal/fabriccore/boltpull.go:153,161`).
- The Constraints say nearly every board commit carries the event file. So origin's incoming commit nearly always touches the file a local append left modified, and git refuses to overwrite a locally modified file.
- `writePushed` then refuses: "the board could not be brought up to date" (`internal/boardengine/board.go:312-317`).
- The writes that fail this way:
  - the landing's done mark (`SetStatusPushed`), which "the run acts on … only once origin holds it";
  - `SetAheadOf`;
  - owner claims.
- Event appends come from config sets, loom verbs and dobby probes, so this window opens far more often than today's board-write window. The record never mentions it.
- Fix: commit the appended line in the same lock hold, scoped to the event file the way `CommitWritten` scopes its paths. Or fold uncommitted event lines into the pull. State that in D8.

**2. LOW, design, D9 (`_lym/discussion/decision-record.md:206-208`): D9 records board writes only in the board's write section, but pulled board writes commit outside it.**
- `writePushed` uses `CommitWritten` and `PullThenCommitWritten` under fabric's own `acquireWriteLock` (`internal/boardengine/board.go:275-320`; `internal/fabricengine/bolt.go:52-80,194-238`). That path carries the landing done mark, `ahead_of` and owner or machine claims.
- These status and owner changes therefore make no event, although D9 lists status changes.
- If a plan placed the append inside the write callback, D8's held-lock rule would not cover it. An append that takes the board lock again on a new file descriptor in the same process blocks: a deadlock.
- Fix: name these writes in D9, or exclude them as D9 excludes row status writes. Say which lock holder appends.

Tool calls (each one read what the manifest lacked):
1. `board.go:100-140` and the sync and `writePushed` lock lines: needed to see how the write section and the pulled write take the lock.
2. `fabricengine/bolt.go` commit, staging and lock-user grep: to learn what `CommitWritten` stages and who else takes `board.lock`.
3. `bolt.go:194-260,345-380` and `judgeWrittenPaths`: to see the pull-then-commit path and its dirty skip.
4. `BoltSkipDirty` sites, the board replay field-table doc and the upsert allowlist: to confirm what causes a dirty skip and how unknown keys replay.
5. `fabriclayout` skip constants and `boltpull.go`: to confirm the dirty skip comes from a failed fast-forward or replay.
6. The `Claims` of `FabricReplay` and of the heddle `Replayer`: to check whether an existing replayer would claim the event file.

I created no throwaway repositories.
