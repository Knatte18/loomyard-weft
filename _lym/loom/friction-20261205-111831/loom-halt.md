loom halted blocked at Darn-Write

```
# The parent lock already grants in queue order: no change This change is empty. The reported fault was that the parent lock granted a later waiter before the first. The logs of the incident show that the lock granted in queue order, so there is nothing to fix. ## Evidence On 2026-12-04, two runs waited for the lock on `main` while `intake-real-issue-filter` held it. Their archived logs give this order: - 13:35:07.080: `farm-compiler-crash-as-failure` logs `waiting for the parent lock`, holder `intake-real-issue-filter`. - 13:40:53.746: `farm-skip-selftest-fallback` logs `waiting for the parent lock`, same holder. - 13:40:56.430: the holder releases.   `farm-skip-selftest-fallback` then finds the lock free but not its turn, and logs `holder=""`. - 13:40:56.433: `farm-compiler-crash-as-failure` logs `the parent lock wait ended`, `granted=true waited=5m49s`.   That is one wait with no break, from 13:35:07. - 13:47:37.680: `farm-skip-selftest-fallback` is granted the lock next, after the first run released it. The run that queued first was granted first. The earlier report took `farm-compiler-crash-as-failure`'s grant time, 13:40:56, for the time it queued. What the incident cost was a missed landing batch. Commit `6c5160b93` already fixed that. ## Design decisions - No test is added.   `TestTryAcquire_GrantsWaitersInTicketOrderSkippingDeadOnes` in `internal/parentlock/store_test.go` already queues waiters behind a holder.   It checks that the later waiter is refused on the free lock while the first is granted. ## Merge danger **Door:** two-way **Blast radius:** none; way forward: record the answer with "lym loom decision add", then run "lym loom resume"; once the task's scope is closed, file the call instead as a board note for a new task with "lym board upsert" and kind note, titled "Decision for <slug>: <call>" and saying the scope is closed, then run "lym loom resume"
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/parent-lock-grant-order/.lym/logs/trace-20261205T110718Z-982d16f72332bdcf-992699.log

history:
- Preflight / done / 2026-12-05T11:07:17Z
- Record-Write / done / 2026-12-05T11:07:18Z
- Drift-Baseline / skipped / 2026-12-05T11:07:18Z
- Drift-Await / skipped / 2026-12-05T11:07:18Z
- Drift-Expect / skipped / 2026-12-05T11:07:19Z
- Darn-Write / stuck / 2026-12-05T11:11:43Z
