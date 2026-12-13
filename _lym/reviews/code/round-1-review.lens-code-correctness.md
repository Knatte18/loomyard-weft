```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes through concrete cases.

## Cases run

- **`lockAsHolder`**
  - Lock free and the record written: it returns acquired, and `board.holder.json` names this pid. Correct.
  - The record write fails: it logs and keeps the lock. Correct as documented, but the next takeover then reads a missing or stale record (F1, F4).
  - Lock held: it returns nil and false. Correct.
- **`endHolder`**
  - No record (an older-build holder, or a failed write): it returns nil, logs nothing and ends nothing. Wrong (F1).
  - Record names a live pusher registered under `HubOwner`: SIGTERM, then the wait, then ended. Correct.
  - Record names a pid that is gone: the lister prunes it, `ended` is empty, and it logs "registered nowhere". That log is misleading but harmless.
  - Record names a pid now reused by another `HubOwner` process: that process is ended (F4).
  - `SurvivorsError`: the error is returned, and `Run` returns it before `noteDeclined`, so nothing is written to the ledger. Correct.
- **`lockOrTakeOver`**
  - Lock acquired: returned as is. Correct.
  - `EndHolder` nil: returns not acquired. Correct.
  - Ledger read fails: `Run` now returns an error where it used to exit with "declined" (F6).
  - Stalled, then `EndHolder` succeeds: the holder's flock goes with its exit, and the second `Lock` succeeds. Correct.
  - Two newcomers race: the second ends the first, which is the new holder (F2).
- **`holderStalled` / `attemptDeadline`**
  - Board entry `{FirstOwed: now-41h}`: deadline is now-41h, so stalled. Correct.
  - Board entry with `LastAttempt` an hour ago and a 60 s interval: within the grace. Correct.
  - Records target waiting for a milestone: the deadline's max-age term matches `nextDue` (run.go:601). Correct.
  - Network failure: `IntervalS` is the base, and the host wait (up to 30 min) fits in the 1 h grace. Correct.
  - Doubled interval: `IntervalS` is honoured. Correct.
  - `OwedSince` is used where `nextDue` uses `FirstOwed`: this can only make the deadline earlier, and after a landed push the two are equal. Correct in practice.
  - Landing target after a landed attempt: never stalled, including when the holder is not waiting on the mark (F5).
  - Entry not owed: unknown. Correct.
- **Healthy holder killed just after a wake**
  - A Go timer runs on the monotonic clock while the ledger is wall-clock, so the first newcomer after a long sleep ends a healthy waiting holder. Ending it mid-wait is safe.
  - Ending it mid-push sends SIGTERM to git, which cleans up its lock files, and the next push retries.
  - The parent step's reset takes the parent lock without waiting (parentseams.go:88-106), so nothing is ended while it waits on that lock.
  - No finding beyond F2.
- **`start`, lock not free**
  - Stalled: it spawns. Correct.
  - A holder that cannot be ended: it spawns on every start (F3).
  - A configured timing longer than the default: it spawns pushers that only defer (F3). A shorter configured timing: the start declines while `Run` would take over, which delays the takeover. Minor.
- **`Run` loop re-lock** (run.go:310): this pusher's own fresh `recordAttempt` keeps the entry unstalled, so it cannot end a pusher that is in fact live. Correct.
- **`holderPath`**: `<name>.holder.json`, with lock `<name>.holder.json.lock`. Correct.

## Findings

- **F1 — MEDIUM, design, `internal/runpusher/holder.go` (`endHolder`, `lockOrTakeOver`).** The takeover silently does nothing when no holder record exists.
  - That is the case for every holder the incident left hung, since they run the older build and never wrote `*.holder.json`, and for any holder whose record write failed.
  - `endHolder` returns `nil` on `!found` with no log (holder.go:81-83). `lockOrTakeOver` has already logged at Warn that it "ends it and takes over" (holder.go:104), then its second `Lock` fails and it exits as before.
  - So the already-hung pushers this task targets are never taken over after the upgrade, and the log claims they were.
- **F2 — MEDIUM, design, `internal/runpusher/holder.go` (`lockOrTakeOver` with `lockAsHolder`).** Racing newcomers end the pusher that has just taken over.
  - Newcomer N1 reads the entry as stalled, ends holder H, takes the lock and overwrites the holder record with its own pid (holder.go:66-71).
  - The ledger keeps reading as stalled until N1's first `recordAttempt`, which comes only after N1's push and round window.
  - So newcomer N2, which reads stalled either before or during that window, calls `EndHolder`, reads N1's pid and ends N1, likely mid-push. Each later start in the window does the same.
  - After a wake, board writes and dobby ticks arrive together, so this chain is likely.
  - Evidence: holder.go:100-108, and run.go:432-449 (the attempt is recorded only after the push).
- **F3 — MEDIUM, design, `internal/runpusher/start.go:222-228`.** A stalled holder that cannot be ended makes every start spawn a pusher, forever.
  - The cases are: no record, registered nowhere, or a `SurvivorsError`.
  - Each start logs Info "has stalled, so a new pusher starts to take over". Each spawned pusher logs the takeover Warn and then exits or fails, on every board write and every dobby tick.
  - Nothing marks the attempt or backs off.
  - The default-timing read in `start` adds pointless spawns on hubs with longer configured timing.
- **F4 — LOW, design, `internal/runpusher/holder.go:53-56,85`.** A stale holder record can end an unrelated hub process.
  - The record holds only a pid, with no start time, and it is never removed when its holder releases the lock.
  - Suppose the current holder never wrote a record, and the old pid was reused by another process registered under `HubOwner`, such as the board server, the Slack relay or the dobby.
  - `EndRecord`'s pid-only match (end.go:152) then ends that process, because runproc's liveness check matches the new process's own record (record.go:266-276).
- **F5 — MEDIUM, design, `internal/runpusher/holder.go:131-132`.** A landing target with landings, no failure and a past attempt never reads as stalled.
  - So a landing holder stuck in `awaitMark`'s timer wait, the same wait-across-suspend fault, is deferred to forever, against the aim that a newcomer never defers forever.
  - The exclusion also covers a holder that is not waiting on the mark: when landings changed during the push, `onMark` is false (run.go:458-463), and that holder is in `awaitDue` with a known due time, so a stall there is hidden too.
- **F6 — LOW, design, `internal/runpusher/holder.go:100-103,115-118`.** A ledger read error in `holderStalled` now makes a newcomer that found the lock held return an error, so the verb exits non-zero. Before, it exited cleanly with the lock-held reason.

## Tool calls

1. Grepped parentlock use in `parent.go` and `parentseams.go`, and runproc's record listing, to judge a kill during a parent-lock wait and pid reuse. My context lacked the parent-lock seam and the lister.
2. Read `parentseams.go:80-140` and `runproc/record.go:225-277`, for the reset's non-waiting lock and the record liveness match by start time. My context held neither.

I created no throwaway repositories.
