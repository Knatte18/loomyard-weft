loom halted blocked at Darn-Write

```
# TestConfigOverRealHub's hub-wide --set failures were already fixed This change makes no code change. The intermittent failures of `TestConfigOverRealHub`'s hub-wide `--set` steps were already fixed by `bbfccc5a6`. ## What failed Every recorded failure of the `board` and `fabric` hub-wide `--set` steps, and of the machine-layer write step, is the same assertion: ``` HEAD in the Bolt checkout touches "_lym/events/hub-events.jsonl\ndigest.md"; want only "_lym/events/hub-events.jsonl" ``` ## Why it failed The write is not racing another process. Each config write appends to the event record and commits the record together with `digest.md`. `digest.md` lands in that commit only when the append changes the file. The digest's header prints the newest event's time to the second, so the file changes whenever a write falls in a later second than the event before it, and otherwise stays the same. The old assertion expected the record alone, so it failed whenever a write crossed a second boundary. ## Why nothing is left to change `bbfccc5a6` replaced the three assertions with `isEventRecordCommit`, which accepts the record alone or the record and `digest.md`. That commit landed after both reported failures, and no recorded run shows the new assertion's message. ## Design decisions - No code changes: the cause is the per-second digest header, and the fix in `bbfccc5a6` already covers both outcomes. ## Merge danger **Door:** two-way **Blast radius:** none; way forward: record the answer with "lym loom decision add", then run "lym loom resume"; once the task's scope is closed, file the call instead as a board note for a new task with "lym board upsert" and kind note, titled "Decision for <slug>: <call>" and saying the scope is closed, then run "lym loom resume"
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/configcli-board-set-flake/.lym/logs/trace-20261205T182221Z-7ce7812afbf526b1-3051815.log

history:
- Preflight / done / 2026-12-05T18:22:19Z
- Record-Write / done / 2026-12-05T18:22:20Z
- Drift-Baseline / skipped / 2026-12-05T18:22:22Z
- Drift-Await / skipped / 2026-12-05T18:22:22Z
- Drift-Expect / skipped / 2026-12-05T18:22:22Z
- Darn-Write / stuck / 2026-12-05T18:25:26Z
