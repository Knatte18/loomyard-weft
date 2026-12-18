```yaml
lens: code-correctness
outcome: reported
```

Correctness lens (code-correctness) on each function and branch the diff adds or changes: one defect found, everything else ran correct.

**Functions and branches run**

- `testmain.Main`: correct. Ran a positional first argument, a `lymtemp.Dir` error, the Windows branch, a socket path over the limit, and a normal run. The body matches the old `tmuxkit.Main` line for line apart from the `testmain: ` prefix.
- `testmain.RegisterKey` and `Registered`: correct. Ran an empty registry and a registered key; both hold the mutex.
- `testmain.KillServer(tmux, key)`: correct. Ran with `TMUX_TMPDIR` set and unset (falls back to `/tmp`); it passes `socketPath(key)` and `-L key`, as the old `tmuxkit.KillOnCleanup` cleanup did.
- `afterRun`, `checkSockets`, `isReedProbeKey`, `leftovers`, `markDescendantsOfEarlier`, `sweep`, `killServer`, `removeDeadSocket`, `setTempEnv`, `setEnv`, `listSockets`: correct. They moved unchanged apart from the `testmain: ` prefix.
- `describeGitEntry` and `removeStrayGitEntry` (`gitentry.go`): **not correct**. Ran each case: not seen, not attributed, own process in the directory, the default case, and every removal outcome. The prefix became `testmain:` with no space after the colon (see finding 1).
- `KillPushersOnCleanup` (`pushers.go`): correct in behaviour. Its `t.Fatalf` and `t.Errorf` texts also lost the space after `testmain:` (cosmetic, part of finding 1).
- gateslot's `IsLeakedProcessLine`, `isNonFailingPackageLine` and `leakedOutsideAnyTest`:
  - With `testmain: process 4242 left running by the package in …` the leak line matches `leakedProcessOpen`. Correct.
  - With `testmain: remove run directory …` the line matches. Correct.
  - With the machine finding `gitentry.go` emits, `testmain:machine finding, this package is not failed for it: …`, the prefix `testmain: machine finding,…` does not match. **Wrong result** (finding 1).
- `tmuxkit.PackageServer` and `KillOnCleanup`: correct. Ran first use and a second call; the key is registered before the server starts, and cleanup goes through `testmain.KillServer`.
- `tmuxkit.serverConfig` with `TMUX_TMPDIR` unset: correct, returns the new message.
- `oslock.AcquireWrite`, `TryAcquireWrite` (lock held and lock free), `AcquireWriteWithin` (deadline runs out, other error), `AcquireRead`, `TryAcquireRead` and `Lock.Release`: correct. A path-taken lock has `release` nil and uses `fl.Unlock`; a file-taken lock uses the stored `release`.
- `oslock.LockFile`, Linux: correct. Ran EINTR (retries), EWOULDBLOCK under `LOCK_NB`, and another error.
- `oslock.LockFile`, other platforms: correct, refuses.
- `lock.acquireNoFollow` after the change: correct. When `LockFile` errors or the lock is held, the caller closes the file; on success it returns `*oslock.Lock`, which `FileLock` now aliases. No caller builds `FileLock{…}` (grep found none).
- `lock.Acquire*` wrappers: correct. A tracked path is refused first; otherwise the call delegates and its error text is unchanged.
- `lymtemp.newRun` and `ownerDead` on `oslock`: correct. Ran a lock error, which removes the directory, and a held lock, which is not dead. Dropping the tracked-tree refusal changes nothing for the system temp root.
- `fswatch.forward`, Errors channel: correct. An open channel drops the error; a closed one returns.
- `shedverbs` `signalled()`: correct. Ran three cases:
  - Signal already arrived: waits on `raised`, then true.
  - `EndedBy` nil, or reporting not ended: false.
  - Ended but no signal yet: waits up to `signalDeliveryBound`. When the signal comes it is true. When the bound runs out with no signal it is false. When `arrived` is set at the moment the bound runs out, it falls through to `&lt;-raised` and answers true.
  - `EndedBy` reads `runproc.ReadOwnEndNotice`, so the 4s wait applies only to an end that named this run.
- `TestLoop_TerminatingSignalIsMarkedInTheLoopLog`, late row: correct. The `sync.Once` delivers SIGTERM into the buffered `received` on the first `EndedBy` call, and `raised` is buffered, so nothing deadlocks.
- `tmuxkitSpawnReference`: correct. Ran `tmuxkit.Socket` (true), `testmain.Main` (false), `testmain.Pids` (false), `testmain.KillServer(` (true) and `see tmuxkit.go` (false).
- `kitMayImport`: correct. `os/exec` is allowed for `lymbin`, `testmain`, `tmuxkit` and `llmkit`. `testmain` as an import is allowed for `tmuxkit` only; another kit is refused, and any other denied import is refused.
- `TestSweep_KillsServersAndPaneTreesUnderItsDirectoryOnly`, second server: correct. A key registered under the binary's own `TMUX_TMPDIR`, started with `-f /dev/null new-session -d`, is killed at cleanup through `KillServer`. The test is tier 2 (`main_integration_linux_test.go:39`).
- `tmuxkit` integration test `socketFile(os.Getenv("TMUX_TMPDIR"), key)`: correct, since Main sets the variable.

**Findings**

1. BLOCKING, design
   - Location: `internal/testkit/testmain/gitentry.go:165`, also lines 167, 175, 169 and 188–200, and `internal/testkit/testmain/pushers.go:34,44`.
   - Summary: the shared-temp `.git` check now prints its machine findings as `testmain:machine finding, …` with no space. gateslot's `machineFindingOpen` is `"testmain: machine finding, this package is not failed for it:"` (`internal/gateslot/runlog.go:495`). So `isNonFailingPackageLine` (`runlog.go:510`) no longer recognises them.
   - Effect: a package whose report carries a leaked-process line next to a `.git` machine finding fails `leakedOutsideAnyTest`. The gate treats it as a real failure instead of a leak-only failure it can rerun. Before the change, both sides used `tmuxkit: machine finding` and matched.
   - Cause: a `tmuxkit: ` to `testmain:` replacement dropped the space. The other `gitentry` and `pushers` lines lost it too (cosmetic).
   - Why no test caught it: `gitentry_test.go` asserts only substrings after the prefix (lines 85, 93, 118, 124).
   - Fix: restore `testmain: ` with the space in every `gitentry.go` and `pushers.go` string.

No throwaway repository created.

Tool calls:
1. Read the `EndedBy` implementations in `battencli/looparm.go` and `loomcli/looparm.go`, `FileLock{` literals, and the tier of the testmain sweep test. My context lacked `EndedBy`'s production source (to judge the 4s wait), whether any caller builds a `FileLock` literal, and the sweep test's tier.
