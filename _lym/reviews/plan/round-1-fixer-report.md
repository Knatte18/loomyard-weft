---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Card 8's doc rewrite covers only the one-farm hold. The socket and drain clauses moved to card 9, which builds them, so the package doc never describes behaviour ahead of its card."
  - id: F8
    disposition: fixed-differently
    reason: "The proposed per-run buffer capped at farmwire.RunBufferBytes would end any large-tree upload with no verdict, since the farm cannot slow the sender on the shared connection. The receiver appends to a spool file under the run's tmp sibling instead, bounded by the RAM root, and a failed spool write ends the run with no verdict. The non-blocking receiver, the answers off Serve's goroutine and the held-unpack row are as proposed."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "The proposed check of -ldflags in the farm-built binary's build settings cannot work: Go omits -ldflags from build info under -trimpath (cmd/go/internal/load/pkg.go:2424-2431, go.dev/issue/52372), and PrebuildLym always builds with -trimpath (internal/gaterun/prebuild.go:58). The proposed card 3 row that builds a main package importing internal/buildvcs has no kit to build an arbitrary main package; lymbin builds only ./cmd/lym and ./cmd/lymfarm. The stamp is pinned link by link instead: TestStampFlags pins the -X arguments and the import path, a new card 4 attempt row pins that prebuild build flags set a linked variable, and TestIdentityOf pins the stamp read. Card 12's parity test drops the identity claim."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: ruling
    reason: "Parent ruling, option (a), carried out on card 6."
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
---

# Round 1 fixer-report

Every edit is under `_lym/plan`. `lym loom validate-plan` passes with informational findings only.

## Changes

- **F1** (cards 5 and 6): card 5 creates `FarmGoCacheDirName` and `FarmGoModCacheDirName`, and `sweep` keeps both. Card 6 replaces `GOCACHE` and `GOMODCACHE` with those directories in every command's env and in the prebuild's env. It gains a row in which two runs under one RAM root reuse cache entries. The GOENV sentence was changed in the self-check (below).
- **F2** (cards 6 and 11): card 6 drops "passes its own environment on". It lists the entries it replaces in the sent env: HOME, TMPDIR, `gateslot.InheritEnv`, the caches, PATH, `gaterun.EnclosingGateEnv` set to the runner's pid, and `runEnvKey`. Card 11 strips `XDG_RUNTIME_DIR` and `DBUS_SESSION_BUS_ADDRESS`, and states the farm-only bound with D11 narrowing it later. Card 6 gains env and process-cap rows. Card 4's no-scope sentence now rests on the stripped variables, as `internal/proc/memorycap.go:42-48` reads.
- **F3** (cards 6 and 7): card 6 creates `runEnvKey` and adds it to each command's env. Card 7's runSession starts the runner with that key set to the run directory's name. Its kill path kills the runner's group and then every process carrying the entry through `proc.PIDsWithEnv` and `proc.SignalProcess`, before it removes the run directory and releases the slots. The bound now reads: a process that clears its environment and leaves the group escapes. The overview's bound line follows.
- **F4** (card 7): the `sleep 600` row expects a timed-out result. A new row uses a shell script as runner that ignores stdin close and SIGTERM and starts a `setsid`-style sleep in its own group, and checks no result, both processes gone, the directory removed and the slots released.
- **F5** (card 6 and the overview): card 6 edits `pattern/PATTERN-test-isolation.md`'s farm bullet as proposed, and the overview's Shared Decisions line follows. Only test files under `internal/testkit/` fall under the `os/exec` ban (`PATTERN-test-isolation.md:188`), so no scan blocks the runner test.
- **F6** (card 11): `testRequest` is under Edit with `farmGrace`. The row shortens the grace beside `timeoutUnit`.
- **F7** (cards 8, 9, 10, 12 and 13): every card now holds `internal/gatecli/doc.go` under Edit with its passage. Fixed differently: the socket and drain clauses went to card 9 (see the self-check).
- **F8** (card 7): no receiver blocks, and the answers and queue reports go out from goroutines other than Serve's. Data goes to a spool file (fixed differently, see frontmatter). `runSession` gains an unpack seam and a `dialer.serve` row that holds the first run's unpack while the second run's cancel still flows.
- **F9** (cards 1, 4 and 11): `TierCommand` carries the memory limit, its MB and the session cap key. `Attempt` commands carry them. Card 11 fills them and gains a `TestFarmRunRequest` row. Card 4 states that `proc.ErrMemoryCap` gives a refusal, so no verdict.
- **F10** (cards 11 and 12): `farmLease` holds `Release`. Card 12's fake lease implements it, and two rows check the release.
- **F11** (cards 3, 4 and 12): fixed differently, see frontmatter.
- **F12** (cards 4 and 11): the caller's deadline is counted from the return of the tree function `lease.Run` calls, plus a setup allowance. Card 4's prebuild cut by the context gives exit 1 with the timeout flag, and gains a 1 ms row.
- **F13** (cards 9 and 12): card 12's `startFarmListener` ends a differing listener at once only when its state shows no active run. Otherwise it waits out the drain once a second, prints that wait, and then starts the new listener. Card 9 adds `State.ActiveRuns`, a token-digest drain cause, the new `listenerDrainCause` signature `(replaced, cfg, bound, boundTokenDigest, tokenDigest)` and rows for both.
- **F14** (cards 9, 11 and 12): the drain releases a granted lease that has no run request, and `FarmLease.Run` returns a `*FarmRefusal` before the start. Card 11 maps that refusal to `fallback`, and card 12 lists it among the pre-run failures. The drain row and the line 50 bound were updated.
- **F16** (card 7): the unpack refuses parent paths that run through a symlink. Self-check changes widened it (below). A row was added.
- **F17** (card 7): `dialLoop` is under Edit. Its comment and the PATTERN dial-loop bullet drop "spawns nothing", since a run start frame now drives the runner start.
- **F18** (card 6): renamed to `runner_integration_linux_test.go`.
- **F19** (card 12): the drain row requests through `gateslot.RequestFarmLease`. A gate call in the same state runs locally.
- **F20** (card 11): `runFarmAttempt` prints `envOverrideLine` and heads the log with it. `tierEnd` carries the trimpath note into `tierResult.trimpathNote`. A row was added.
- **F21** (card 10): the second option the fix offered. `longWait` and `ranEveryListedTier` keep today's reading, bounded by `chooseCap`'s existing rule that a mis-picked cap costs cache money only, never a verdict (`internal/gatecli/detachfront.go:471`). I first applied the first option. The self-check showed it would disable `longWait` for any hub that routes tiers to the farm (below).

No test code changed, since this round edits the plan only, so nothing was red-checked.

## Self-check

- fix-consistency, MEDIUM: card 12's once-a-second pair wait had no wake-up entry. **Fixed**: card 12 adds `cmd/lym#unboundedWaitFiles` and `pattern/PATTERN-daemon-wakeups.md` under Edit, with a bullet.
- fix-consistency, LOW: card 1's `RunBufferBytes` was described as the listener's buffer alone. **Fixed differently**: the spool change below means card 7 no longer uses `RunBufferBytes`, so card 1 is accurate as it stands.
- fix-consistency LOW and fix-proposal LOW (merged): card 8's doc rewrite named the socket and drain, which card 9 builds. **Fixed**: card 8 keeps the one-farm clause only. Card 9 holds `internal/gatecli/doc.go` under Edit and adds the socket and drain clauses.
- fix-consistency, LOW: card 6's Uses list lacked the symbols it reads. **Fixed**: added the two lymdirs constants, `gaterun#EnclosingGateEnv` and `gateslot#InheritEnv`.
- fix-claims, MEDIUM: the GOENV claim fails when the sent env carries `GOENV` or `XDG_CONFIG_HOME`. **Fixed**: the runner sets `GOENV=off` in the commands' env and the prebuild's env, and the false sentence is gone.
- fix-claims, MEDIUM: card 4 never put the prebuild under the timeout context. **Fixed**: the prebuild and the commands run under one context bounded by the timeout.
- fix-claims, LOW: the trimpath row needs `GOFLAGS`. **Fixed**.
- fix-proposal, BLOCKING: the unpack let a write through a symlink in the final component, or through a hard link. **Fixed**: the unpack refuses every type but file, directory and symlink. It creates each entry with no existing entry at its path, a file through `O_CREATE|O_EXCL|O_NOFOLLOW`. The row covers both cases.
- fix-proposal, BLOCKING: an 8 MiB cap on the upload buffer ends large trees with no verdict. **Fixed**: replaced by a spool under the run's `tmp`, bounded by the RAM root (F8, fixed differently).
- fix-proposal, BLOCKING: the setup allowance was a production constant the tier0 row could not shorten. **Fixed**: `testRequest.farmSetup` was added and the row shortens it.
- fix-proposal, MEDIUM: memory-capped tiers always get no verdict on the farm. **Fixed**: `farmRoute` keeps a tier with `memory_mb` local until D11, and `TestFarmRunStaysLocal` covers it.
- fix-proposal, MEDIUM: the Go caches in the RAM root are never trimmed. **Fixed**: card 7 states the bound until D13's trim. A full root answers busy, so each call runs locally with no false verdict, and the busy reason names the cache directories to remove.
- fix-proposal, MEDIUM: filtering `longWait` by host disables it once tiers go to the farm. **Fixed**: switched F21 to the fix's second option (see F21).
- fix-proposal, MEDIUM: the overdue row's grace could fall below the pipe wait and the runner's start. **Fixed**: the run-session test states a 1 s timeout, a 2 s grace and a 100 ms pipe wait.
- fix-affected-set: no findings. It left F3, F13 and F20 unchecked.

## Disputed

None.

## Deferred

None.

## Rulings

- **F15**: the parent ruled option (a) through the decision added by `ly:LOOM`, "A nested gate call on the farm runs unslotted". Carried out on card 6: the one-slot pool stays. Card 6 now says that a nested `lym gate test` on the farm finds its tree outside every hub, so it runs unslotted from the tree's own gate config, which the farm run's own slot bounds. The claim that it inherits a slot as it does locally is gone. The ruling was neither mistaken nor redundant, and I sent the parent no message.
