```yaml
lens: fix-code-correctness
outcome: reported
```

Checking: correctness of the code changed by the F1–F7 fixes (lens fix-code-correctness).

**1. MEDIUM: the fabric push skip says the dobby's tick starts the pusher, which is not true for every pair**

- **Changed text:** `internal/fabricengine/spawn.go`, `SpawnDetachedPush`. This covers the doc line "the dobby's tick starts it" and the log message "so the dobby's tick starts the pusher". The matching bullet in `_lym/landing/summary.md` ("the one a fabric commit starts included ... starts them unconfined") is affected too.
- **Evidence:** the tick starts pushers in only two places:
  - `restartHubPushers` (`internal/beamcli/dobbydeps.go:380-403`) covers prime, board, landing, and `parentTargets`. The last is only "each pair target whose ledger entry holds landings, dropped ones or owed hand-overs".
  - `dobbyRunViews` (`internal/battencli/dobbyreads.go:352,465-466`) covers only batten runs on the board that this dobby drives.
- **Concrete case:** a tented session runs `lym fabric add x`, or commits in a pair that has no batten run. `SpawnDetachedPush` returns nil and writes no ledger entry, so neither path ever starts that pair's pusher. The branches stay local until some later fabric commit or push is made outside a tent. Before the fix, a pusher did start and could push while the session lived.

**2. LOW: a skipped spawn is still reported as a spawned push**

- **Changed text:** the new `tenting.Inside()` branch returning nil in `SpawnDetachedPush`.
- **Evidence:**
  - `runAdd` (`internal/fabriccli/fabric.go:544-550`) appends `KindPushSpawned` "detached" for both worktrees whenever the error is nil.
  - `SpawnStatusPush` returns `Spawned: true`, so `AnchorChange.Finish` (`internal/fabricengine/anchorchange.go:611-620`) records the same.
- **Effect:** inside a tent, the verb's mutation record now claims a push that was never started. The `FABRIC_SKIP_*` variables already behave this way, but an agent in a tent does not set those and has only this record and an Info log to go by.

I found nothing else:

- **Changed signatures:** every caller of `RefuseHubDaemonInTent` and `RefuseHubDaemonFromSession` is updated.
- **`startFarmInBackground`:** the moved refusal runs only when a start is due and before the stamp is written.
- **Pusher log branches:** the ones in `SpawnSync` and `starter.start` keep their return values.
- **`tmuxkit`:** no test sets the tent mark in a way that the new unset would defeat.

No throwaway repositories created.

Tool calls:
- Grep of `battencli` and `fabriccli` for pusher starts and `SpawnPairPush` callers: my context lacked which pairs the tick reaches.
- Read of `dobbyreads.go:345-479`: my context lacked the filter in `dobbyRunViews`.
- Read of `fabric.go:505-564`: my context lacked how `runAdd` records the spawn.
- Grep of tests for `LYM_TENTED`: my context lacked whether any test relies on inheriting the mark past `tmuxkit.Main`.
