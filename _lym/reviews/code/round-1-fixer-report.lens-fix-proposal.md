```yaml
lens: fix-proposal
outcome: reported
```

No findings from the fix-proposal lens: I could not build a concrete case where a proposal I checked (F1, F2, F3, F5) is wrong.

- **F1 (`runFarmStart` refuses only while no listener is live):**
  - With a live listener, `startFarmOverSSH` calls `ensureFarmListener`, which starts nothing when `readListener` reports live. `startFarmListener` keeps its own narrowed refusal, so a listener that dies between the two reads still refuses with a way forward.
  - `startFarmInBackground` only stamps when `farmStartDue` holds, and that needs a live listener. A narrowed session with no listener therefore writes no stamp, and the suppression the review described cannot arise.
  - The writes `runFarmStart` makes (farm directory, start lock, runproc registration) all sit under `HubScratchDir`, which is the Bolt checkout's `.lym`. The area docs say the Bolt checkout is granted whole with write.
  - The review's "unverified" fact, that the narrowed domain lets `ssh` connect, is still unproven. `SessionPlaces` and `docs/overview.md` say a narrowed session keeps the area's grants outside the hub, which is where `ssh` and `~/.ssh` live. If `ssh` is blocked there, the child's SSH start fails and logs, but no stamp results from this change, so nothing worse than before follows.
- **F2/F3 (narrowed skip of another pair's push, board admitted):**
  - The `PushOwed` guard mirrors the `PushPair` guard, and the pair list holds no prime, so the prime needs no case.
  - A narrowed strand name that does not parse yields slug `""`, so every pair is skipped, the session's own included. That matches the same reading in `runpusher`.
  - For the board target, `LockPath` and the push ledger sit under `HubScratchDir`, and the spawn runs in the Bolt directory, all granted. The pusher's `WorktreeGone` stats the prime's `.git`, which lies outside the domain. I did not confirm that a stat there is allowed, but that call is unchanged by this fix and is not a defect it introduced.
- **F5:** The doc wording matches `recordSpawn`, which drops `ErrSpawnSkipped`. The `PushPair` and `PushPrimeRecords` docs now say they may return it.

Throwaway repositories created: none.

Further tool calls (3):
1. `sed` of `internal/areaengine/session.go:53-80` — my context lacked what `SessionPlaces` grants, for the F1 SSH question.
2. `grep` of `LockPath` in `internal/runpusher/target.go` and of the ledger paths in `internal/pushledger/ledger.go` — my context lacked where the board pusher's lock and ledger live.
3. `sed` of `internal/runpusher/run.go:112-150` and `440-460` — my context lacked what the board pusher reads outside the narrowed domain.
