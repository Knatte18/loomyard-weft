```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff adds or changes, I ran one concrete case through the code.

**Cases run:**
- `beamcli.runDobby` with `pusherHost` nil, as in beam's test binary: nothing is installed. Correct.
- `beamcli.runDobby` with `pusherHost` set: `defer pusherHost(ctx)()` runs `pusherHost(ctx)` at the defer statement, so the host is installed before the dobby runs and removed on return. Correct.
- `HostPushersInProcess` with a live ctx: it sets the round window and installs the host. Uninstall does not reset the window, but its only caller uninstalls when the dobby exits. Correct.
- `runpusher.HostInProcess`, install then uninstall: it swaps the host in and restores the previous one. Correct for its single caller.
- `spawnOrHost` with no host: it falls back to `spawnPusher`. Correct.
- `spawnOrHost` with a host: the goroutine runs `host.run`. A panic is recovered and logged. Not correct when the panic hits while the pusher holds its lock: see finding 1.
- `runPusherInProcess` for a records target whose `primeOfHub` fails: it logs and returns, writing nothing to the ledger. The verb behaves the same way (it prints and sets the exit code). Correct.
- `runPusherInProcess` for the board target: `PauseHolds` reads the carried non-exempt gate. A hub entry covers slug "" so the attempt is held, and an unreadable record reads not covered, as before. Correct.
- `pusherNetworkContext` outside a hub: `PassGate` returns ok false and ctx comes back unchanged. The board's `GateCoveredContext` then falls back to the dobby's installed gate, but no pause record exists there anyway. Correct.
- `pusherNetworkContext` for a pair: the gate is built over the prime with `Slug` set to `t.Slug` and `ExemptAll` true, so the wait passes at once and the push is marked in flight under the slug. Correct.
- `pusherDeps` for the landing target: `PushTip` runs with `options.Context = network`. `HandOver` carries the context. Correct.
- `pusherDeps` for a records target and a pair: `push.Context = network`, and the capped copy keeps it. Correct.
- `PushPrimeCodeTip` with a nil `opts.Context`: it falls back to the background context, then to the installed gate, which never errors, as before. Correct.
- `PushPrimeCodeTip` under a carried exempt gate: it is admitted at once. The new error branch can only fire on a non-exempt carried gate whose ctx ended, and it wraps the error. Correct.
- `pauserecord.GateCovered`, which now delegates to `GateCoveredContext(Background)`: same result as before. Correct.
- `GateCoveredContext` with a carried gate: it reads the carried gate first. With neither gate it reports false. Correct.
- `lockAsHolder` in the dobby: `InProcess` is true. In the verb process it is false. Correct.
- `endHolder` with a live record marked `InProcess`: it returns (false, "", nil). `lockOrTakeOver` then re-locks, fails, finds `!ended`, sees the holder stalled and calls `noteTakeoverFailed`. Start spawns none for an hour, then one goroutine that logs and exits. Correct: no pile-up, and the stall stays recorded in the ledger.
- `endHolder` when the holder record failed to write: it falls back to `registeredPushers`, which finds no hosted pusher because none is registered, and logs "cannot be ended". Correct.
- `starter.spawn`, now `spawn(t)`: same conditions as before, and the fake spawn builds `pusherRequest(t)`. Correct.
- Hosted pusher after the dobby's binary is replaced: `pushUntilLevel` returns stopped right away at `run.go:411`. No push goes out until the dobby re-execs, which is held while a hibernate sequence is in flight (`dobbydeps.go:595`). A spawned pusher would have run the new build instead. See finding 2.

**Findings**

1. **MEDIUM, design, `internal/runpusher/inprocess.go:52-58`.** A hosted pusher that panics while it holds its target's lock leaves the lock held.
   - `Run` releases the lock only on its normal path (`run.go` Run: `release()` after `pushUntilLevel`, never deferred).
   - The recover in `spawnOrHost` ends the goroutine but never closes the lock's file. The gofrs `flock.Flock` (`internal/lock/oslock/oslock.go:25`) keeps the descriptor open until a GC finalizer happens to close it.
   - Until then, every start finds the lock held. A takeover after the stall grace refuses the `InProcess` holder (`holder.go` endHolder).
   - A process pusher that panicked exited and freed the lock at once. So the summary's claim that a panic ends that pusher alone and the next start runs it again holds only once the finalizer happens to run.
   - The test's panicking board pusher panics before it takes a lock, so the test never exercises this.

2. **LOW, design, `internal/runpusher/run.go:411`, now reached from `internal/loomcli/pusher.go` runPusherInProcess.**
   - Once the dobby's binary is replaced on disk, each hosted pusher start exits at once, until the dobby re-execs.
   - The prime dobby defers that re-exec while a hibernate sequence holds it (`internal/beamcli/dobbydeps.go:595`, `holdReexec`).
   - Every target's pushes therefore stop for the window between the binary swap and the re-exec. Before this change, a spawned pusher ran the new build and pushed.

No throwaway repository was created.

Tool calls:
1. `oslock.go` Lock struct, `NewDeps` pause reads and `noteDeclined`: to learn whether a leaked lock frees itself, and how the board's `PauseHolds` was set by default.
2. `run.go` `binaryReplaced` call sites: to find where a hosted pusher exits on a replaced binary.
3. `pushUntilLevel` head and the beamcli `selfexec`/re-exec sites: to learn when the dobby re-execs.
4. `dobbydeps.go` `holdReexec` and its hibernate carrier: to learn how long a re-exec can be held.
