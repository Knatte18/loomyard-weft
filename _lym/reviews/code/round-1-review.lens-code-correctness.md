```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**Cases run**

- **`holdToolchainParent`, parent that `MkdirAll` cannot create:** it warns and returns a no-op release. No sweep and no mark, as its doc says. Correct.
- **`holdToolchainParent`, `TryAcquireWriteLock` error (for example a refused tracked path):** it warns, then `AcquireReadLock` on the same path fails too. It warns and returns a no-op. Correct.
- **`holdToolchainParent`, sole start (`ok`):** it sweeps and releases. gofrs/flock v0.8.1 `Unlock` does `LOCK_UN` and then closes the fd (`flock_unix.go:97-105`). It then takes the shared lock on a new fd. Correct.
  - Window: another start B can take the exclusive lock between A's release and A's `RLock`. A has no staging directory then, because unpacking happens only in `storeToolchain` during `serveStored`, which runs after `holdToolchainParent` returns. So B's sweep cannot reach anything of A's. Correct.
- **`holdToolchainParent`, a live server holds the lock shared:** `TryLock` gets `EWOULDBLOCK` and returns ok=false with no error. It logs Info, leaves the staging directories and takes the lock shared beside the other server. Correct.
- **`holdToolchainParent`, another start holds the lock exclusive while it sweeps:** `AcquireReadLock` blocks until that sweep releases. The wait is finite. Correct.
- **`holdToolchainParent`, `sole.Release()` fails:** v0.8.1 returns before `Close`, so the fd keeps its exclusive lock. `AcquireReadLock` opens a new fd, and flock locks on separate open file descriptions conflict even within one process, so it blocks forever. That contradicts the doc's "the start goes on". `LOCK_UN` on a valid fd practically never fails, so this is reported as a NIT.
- **Lock conflicts within one process (focus 2):** each acquire calls `flock.New` and opens its own fd (`setFh`, `flock.go:128`). flock(2) locks belong to the open file description, so two holders in one process conflict, and `Release` closes the fd. The live-server row in `TestRun` therefore works as designed. Correct.
- **`serveHeld`:** `defer holdToolchainParent(opts.ToolchainParent)()` evaluates the hold at once and defers only the release. The defers unwind in this order:
  1. `os.Remove(pidPath)`
  2. the live lock's release
  3. the install lock's release

  Every return after the hold releases it: a pid-file error, a pairing read error, `storePairing`, `loadPairings` and the normal return. The returns before it, a probe failure or a restore, never took it. The update path releases it before `restartAs` execs, and the fds are close-on-exec anyway. A root-mode start still calls `prepareInstallDirs` before the hold, and the hold's `MkdirAll` is then a no-op. Correct.
- **`storeToolchain`, store lock error:** it returns the error, and the earlier defer still closes the stream and removes the staging directory. Correct.
- **`storeToolchain`, two servers keeping the same version at once:** A takes the store lock, finds no program, removes the target and renames its copy into place. B then finds the program, `openToEveryUser` succeeds, it returns nil and its own copy's staging directory is removed. Neither copy is replaced while the other server runs from it. Correct.
  - The parent exists before the lock file is opened, because `openToolchainStream` creates the language directory under it.
  - The ignored `Release` error has the same shape as `held.Release()` elsewhere.
  - No order inversion with the live lock: a start never takes the store lock.
- **`serveOptions`:** `-test-toolchains` with `-test-root` replaces the parent. Without `-test-root` it is ignored, which matches the doc's "Beside it". An empty value keeps `&lt;root&gt;/toolchains`. Correct.
- **`sharedFarmToolchains`:** one `MkdirTemp` per binary. A failure is cached, so every caller fails with it. The directory lies under the run directory that `tmuxkit.Main` removes through `lymtemp.Remove` after `m.Run`. The distributions are 0755 and owned by the test user, so `RemoveAll` succeeds. Correct.
- **`refuseASecondFarmAndDrain` on the first server's test root:** apart from the RAM root, the second server writes only to its own install directory. Its RAM root is a tmpfs in its own mount namespace, and the first server's tmpfs is not visible there, so emptying the host-side directory touches nothing of the first server's. The toolchains no longer live under the test root. Correct.
- **`TestRun` condition `os.IsNotExist(err) != !tt.liveServer`:**
  - live=false: it fails unless the directory was removed.
  - live=true: it fails if the directory was removed.

  Correct.

**Findings**

1. **NIT, design:** `internal/farmserve/provision.go:544-550`. When `sole.Release()` fails, its fd stays open and holds the exclusive lock. The next `AcquireReadLock` in the same process then blocks forever, against the doc's "the start goes on". Evidence: v0.8.1 `Unlock` returns before `f.fh.Close()` on a `LOCK_UN` error (`flock_unix.go:97-101`), and `provision.go:550` blocks. It is practically unreachable.

**Tool calls**

1. I read gofrs/flock v0.8.1 `Unlock` and `setFh`, and `prepareInstallDirs` in `serve.go`. The manifest held neither the library's release semantics nor the body of the root-mode preparation.

I created no throwaway repository.
