```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each changed function and branch through concrete inputs.

**Per function or branch: the case run, and whether it is correct**

- **`boardengine.HubConfig`**
  - `LoadConfig` fails: it returns `Config{}` and the error, and nothing reads the config. Correct.
  - `LoadConfig` succeeds: `Path` becomes `fabriclayout.BoardDir(hubPath)`, then `ApplySkipEnv` runs. With `BOARD_SKIP_GIT=1` it sets `SkipGit`, and `BackoffSleep` stays nil. That is the same order and the same fields as the old `OpenHub`. Correct.
- **`boardengine.OpenHub`**
  - A config error is returned with a nil board, as before.
  - On success it calls `New(cfg)` on the config `HubConfig` returns, which already has `Path` and the skip env applied. The behaviour is unchanged. Correct.
- **`runpusher.BoardDoneWrite`**, called with `backoffSleep` nil and run `"x"`:
  - `cfg.BackoffSleep` is nil, so the push sleeps for real, as the old `OpenHub` config did.
  - `SetStatusPushed` returns `ErrTaskNotFound`: it returns nil, as before.
  - `SetStatusPushed` returns any other error: the error is returned.
  - `HubConfig` fails: the error is returned.
  - `hubPath` is captured when `parentSeams` builds the seams, which the old closure also did (`parentseams.go:143`). Correct.
- **`parentSeams` `DoneWrite: BoardDoneWrite(hubPath, nil)`**: production behaviour is identical. Correct.
- **`landingshed.newParentGuard` `sleep: deps.Lock.Sleep`**, with `Sleep` nil:
  - `Waiter.Sleep` is nil, so `Waiter.sleep` uses a real timer (`parentlock/acquire.go:44-55`). The production floor is unchanged.
  - With `Sleep` set, it is used for both the poll delay and the floor remainder (`acquire.go:72,77,93`). Correct.
- **`shortLockPoll`**:
  - ctx already cancelled: it returns `ctx.Err()`, possibly after a race with the 10 ms timer, which only adds 10 ms.
  - Inside `Waiter.pause` when the watch delivers a change: `cancel()` makes it return `context.Canceled`, then `ctx.Err()` is nil on the parent ctx, so the floor remainder sleeps 10 ms. No spin, and it terminates. Correct.
- **`parentFixture.deps` (`if deps.Parent.DoneWrite != nil`)**:
  - A target whose seams have a nil `DoneWrite` keeps it nil.
  - Otherwise it is rebuilt with `f.h.Path`, the hub path production reads from `t.Location.HubPath` in this fixture, and with a sleep that returns at once.
  - Refused-push retries still run, only without waiting. Correct.
- **`BisectionStops`, phase `ACulpritLeaderWithNoAttemptLeftStopsWithNoFixer`**: on a fresh hub the queue is empty, so dropping `clearQueue` loses nothing. `addWorked("fourth")` gives the member that `join("fourth")` needs, which an earlier phase used to supply. The batch of `spent` and `fourth` fails on `fail.txt` and blames `spent`, and the run stops with "spent every attempt". Correct.
- **The remaining split flows**: each new flow's first phase builds its own runs from a fresh hub. Each `clearQueue()` there acts on an empty queue. `BatchGivenUpForItsLeader` adds `waiter` in its first phase before the later phases' `clearQueue("waiter")`. Correct.

**Findings:** none.

**Tool calls**
1. `parentlock/acquire.go` lines 25-60, `parentSeams` start, `ApplySkipEnv`: to confirm how `Waiter.sleep` falls back to a real timer, how `hubPath` is captured, and what `ApplySkipEnv` sets. My context lacked all three.
2. A grep of `acquire.go` for the floor and sleep call sites: to check whether a one-second floor applies outside `Sleep`.
3. `acquire.go` lines 60-108 (`pause`): to trace the cancel-then-floor path under `shortLockPoll`.

No throwaway repositories created.
