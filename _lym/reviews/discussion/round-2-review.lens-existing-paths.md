```yaml
lens: existing-paths
outcome: reported
```

Paths traced, per decision — survives or breaks:

- D9 replay-loss events — `writePushed`/`ownerset` pulls (`board.go:308`, `ownerset.go:51`): survives (outcome can reach the boardengine caller after lock release).
- D9 replay-loss events — boardengine's own pusher (`sync.go:58` → `Bolt.Push` → `retryBoltPush`/`replayBoltOntoUpstream`, `pushclassified.go:1117-1144`): **breaks** — losses reach only `logReplay`.
- D9 replay-loss events — dobby's `pullBolt` (`beamcli/dobbydeps.go:1056`): **breaks** — only logged.
- D8 append outside write section → "staging the event file alone": **breaks** — neither existing Bolt commit verb can do it (finding 2).
- D9 config events — hub-wide path (`configcli/hubwide.go:156-169`, under `CommitWritten`'s lock): **breaks** if the append sits inside the write closure; record silent on placement.
- D8/D9 event line from write section vs save/rollback (`board.go:196-218`): **breaks** if appended before render — a rolled-back write keeps its event line.
- D8 uncommitted write-section line vs pulled write (`writePushed` → `runPull`, dirty-skip `boltpull.go:152-161`): survives — same window board.json already has today.
- D8 replayer claims on mixed commit (board.json + event file), `claimantOf` (`replay.go:460,681`): survives given registration wherever the board replayer is.
- D5 `outsider_text` through `lym board merge` — `Store.MergeTasks` builds kept entry from payload (`store.go:1309-1349`), so the mark must be set internally; D5 says so: survives.
- D5 `outsider_text` through import fold/note (`intake.go:224-311`): survives (set in store, not payload).
- D5 trust read in `intakeImport` (`boardcli/intake.go:322-332`): survives — `GetIssue`/`ListIssueComments` run before `ImportIssue` takes the lock.
- D5 `lym board intake list` without `--full` (`boardcli/intake.go:206-208`): survives — no comment text printed, so no unrecorded outsider comment reaches the agent.
- D6 state-record fields under `UpdateState` (`state.go:168`): survives (tolerant).
- D2/D4 intake record across dobby re-exec: survives — concluded the way `TidyState` is (`state.go:135`).

Findings:

1. MEDIUM, design — `_lym/discussion/decision-record.md:240-243` (D9 replay-loss bullet). boardengine replays its local commits most often in its own pusher (push-rejection replay); that path, and the dobby's `pullBolt`, only log Lost/Refused. So a release or promotion lost there still shows as done in the event record, though the support log (line 43) says the loss is fixed. Evidence: `internal/fabricengine/pushclassified.go:1117-1144`, `internal/fabricengine/bolt.go:116-127,506-519`, `internal/boardengine/sync.go:58`, `internal/beamcli/dobbydeps.go:1054-1063`. (On a changed hunk — the F8 fix; incremental-round severity is the handler's call.)
2. LOW, design — `_lym/discussion/decision-record.md:212-215` (D8). No fabricengine verb commits only the event file while the caller holds the lock: `Bolt.Commit` stages the whole tree; `Bolt.CommitWritten` takes the board write lock itself with no wait bound, so a caller already holding it via `AcquireWriteLockWithin` would wait on its own lock (flock per open file). D8 needs a new fabric commit seam and doesn't name it. Evidence: `internal/fabricengine/recordsgit.go:283-291`, `internal/fabricengine/bolt.go:52-57,75-85`.
3. LOW, design — `_lym/discussion/decision-record.md:244-247` (D9 config bullet). `lym config` on a hub-wide module writes through `newHubCommit`/`reconcileDefaultLayer`, whose write closure runs inside `Bolt.CommitWritten` under the board write lock; a config event appended in that closure waits 5 s on its own lock and is lost. D9 never says the append runs after the commit returns. Evidence: `internal/configcli/hubwide.go:156-169,217-235`.
4. LOW, design — `_lym/discussion/decision-record.md:210-211,233` (D8/D9). The write section saves board.json, then runs `afterSave` and render, rolling back on failure; D9 promises an event only for a committed write, but D8 doesn't place the append after those steps, so a rolled-back write can leave an event line. Evidence: `internal/boardengine/board.go:196-218`.

Tool calls:
- Read `internal/configcli/hubwide.go:140-235` — context held only grep hits on the hub-wide config commit path, not its lock holding.
- Grep `internal/fabricengine/replay.go` for unclaimed-path handling and read `Store.MergeTasks` (`internal/boardengine/store.go:1309-1349`) — context lacked replay's claim logic and how merge builds the kept entry.

No throwaway repositories created.
