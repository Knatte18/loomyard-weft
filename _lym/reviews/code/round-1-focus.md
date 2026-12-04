---
round: 1
focus:
  - "internal/farmserve/provision.go `holdToolchainParent`: settle whether the exclusive-then-shared lock sequence leaves a window where a server unpacks a distribution while a concurrent start's sweep can still remove its staging directory."
  - "internal/lock `TryAcquireWriteLock`, `AcquireReadLock` and `AcquireWriteLock`: settle whether the locks conflict between two holders in one process (the test binary's servers and `serve_test.go` hold them as separate file descriptors), and whether Release closes the descriptor."
  - "internal/farmserve/provision.go `storeToolchain`: settle whether replacing the in-process mutex with a file lock keeps the check-and-keep step single across servers, and whether a lock error or an early return leaves the lock held or the staging directory behind."
  - "internal/farmserve/serve.go `serveHeld`: settle whether `defer holdToolchainParent(...)()` holds the shared lock for the whole serve and releases it on every exit path, and whether a root-mode start still prepares the parent before the lock file is created."
  - "cmd/lymfarm/main.go `-test-toolchains`: settle whether the flag is honored only with `-test-root`, and whether the lymfarm docs and the farmserve docs agree with the flags and locks the diff adds."
  - "internal/gatecli farm tests: settle whether every own-farm test that starts a non-root server takes the shared toolchain parent, whether `refuseASecondFarmAndDrain` sharing `r.testRoot` is safe (RAM root, install directory), and whether `sharedFarmToolchains` cleans up with the binary's run directory."
  - "internal/farmserve/serve_test.go `TestRun` staging cases: settle whether the added live-server case is a duplicate of existing coverage or guards the data-loss path, and whether the `os.IsNotExist(err) != !tt.liveServer` condition still checks what the case names say."
  - "Commit messages and the answer key's board entry: settle whether the diff makes the change the entry asks for, and whether the entry's measurement call (before and after tier2 runs) is claimed anywhere in a commit message without figures."
---

The diff is two commits: a farmserve change (shared toolchain parent with a live lock and a store lock) and a gatecli test change that shares the parent per test binary.
The decision record holds the board entry and two measurement calls; no change description is present.
