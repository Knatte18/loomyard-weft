```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the functions, branches and error paths that c885b93f7 changes.

**List: function or branch, case run, correct or not**

- `handedBackAfter`
  - Nil or empty records, or a record with another key or another action, returns false. Correct.
  - A record at exactly `at` returns false. Correct, since a hand-back always follows its spawn.
  - A zero `at` makes any hand-back count as later. Correct, and it matches the comment on `attemptClosed`.
- `HandedBackSince`
  - An absent file returns false, nil. Correct.
  - An unreadable file returns the error. Correct.
  - A torn line is skipped with a Warn. Correct.
- `attemptClosed`
  - The refactor behaves as before.
  - Its caller gives a wrong result in a state this diff makes reachable: **not correct, C1**.
- `Call.Settle`
  - No attempts, or only attempts at another key, goes to a fresh spawn. Correct.
  - An attempt at the key with no hand-back is reused. Correct.
  - An attempt with a hand-back is skipped, then the call spawns fresh or refuses on the spent budget. Correct.
  - An applied attempt with no hand-back is still refused. After a hand-back it gets a fresh arbiter. Correct.
  - When `Closed` fails, the error is returned, and the driver turns it into a hand-back whose question names it. Correct.
- `Closed` wiring in loom and batten: the path equals the driver's `SettlePath` in both, including batten's lazily loaded deps. Correct.
- Tackler `Closed` in both recipes: same behaviour as the removed loops. Correct.
- `driveNotices`
  - A multi-line reason is folded to one line. Correct.
  - A reason holding `; ` or `: ` does not break the relay's stamp parse, which cuts at the last `; class: `. Correct.
  - A done stop or a relay-only stop is unchanged. Correct.
  - An empty reason, or a failure hand-back: **not correct, C2**.
  - A reason that ends in a period prints `..`. Cosmetic, not raised.
- `handBackRun`: passes `report.Reason`, the same text the report prints. Correct.
- File-length ratchet entry 1030: `drive.go` has 1030 lines. Correct.

**Findings**

**C1. MEDIUM, design. `internal/sheddriver/drive.go#resumeOpenAttempt`**

Summary: a driver restarted while a fresh arbiter judges a repeated halt reads that live attempt as closed. It re-steps the row, and the next halt at the key is then answered with the earlier halt's verdict.

Trace:
1. Arbiter attempt 1 has a spawn record at t1 and a hand-back at t2. The parent resumes, and the row halts again at the same key.
2. With this diff, `Settle` skips attempt 1 and spawns attempt 2 at t3 (`internal/shedarbiter/call.go:157-171`).
3. The driver appends the `SettleSpawn` record only after `Judge` returns (`internal/sheddriver/arbitrate.go`, `if outcome.AttemptDir != before`). While attempt 2 runs, the newest spawn record is still t1.
4. The driver dies and is restarted. `resumeOpenAttempt` finds attempt 2 through `OpenAttempts`. `attemptClosed` then compares t2 with t1, not with attempt 2's own `SpawnedAt`, and answers closed (`drive.go:703`, `drive.go:732-742`).
5. The driver steps the row beside a live arbiter.
6. If the row halts again at the same key, `Settle` tests attempt 2 by its own `SpawnedAt`, finds it open, and returns its verdict for a halt it never judged. That is the defect the task is to remove.

Before the diff no second arbiter attempt could exist at one key, so this is newly reachable for the arbiter. The tackler already had the same window. It also contradicts the function's own doc, "An attempt is open when the settle records hold no hand-back for its stop key later than its spawn".

Fix direction:
- Decide open or closed per attempt, from the attempt record's own `SpawnedAt` through `handedBackAfter`. `TacklerAttempt` and `ArbiterAttempt` both carry it. The arbiter's must come through the seam, because `AttemptEnvelope` returns only the path today.
- Take the envelope only from an attempt that is open. The function now prefers the newest tackler attempt's envelope at the key. That can be the closed attempt of the earlier halt when the second halt went to the arbiter first, and the stop would then carry the earlier halt's reason.
- The existing drive_test row "an attempt a later hand-back closed steps first…" is the table to extend.

I traced this by reading and did not run it.

**C2. LOW, design. `internal/sheddriver/drivehandback.go#driveNotices`** (the reason is set in `drive.go#reportFor`)

Summary: on a failure hand-back, the new `Reason:` clause is empty or misleading, and the real cause is not in the notice.

- `handBackFailure` with an unreadable status builds a zero `Stop`. `reportFor` then falls through to `stop.Key().State`, which is empty, so an unwatched notice reads `Reason: . Answer briefly…`.
- When the step fails to run and the status still says running, the notice reads `Reason: running.`
- In both cases the cause stands only in the report's rules (`handBackStop` puts it in `h.Rules`).

The report's own reason line already had this gap. The diff now sends it to the parent as the stop's reason.

Fix direction: when `handBackStop` has a `cause` and the stop has neither a `Reason` nor an `Error`, use the cause as the reason.

**Tool calls**
1. `NotifyParentHalt`, the stamp writers and readers, and the creel length limits: the context lacked what happens to a longer notice line. The only cap found is 64 KiB, on replies to EXTERNAL.
2. `recordHalt`, `NewestTacklerAttempt`, and where `SpawnedAt` is declared: the context lacked these for the restart path.
3. `relayengine/held.go` `readHaltStamp`: the context lacked whether free reason text could break the stamp parse.

No throwaway repository was created.
