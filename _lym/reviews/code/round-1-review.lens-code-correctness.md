```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the changed Go code, all of it test code. **No findings.**

**List: function or branch, case run, result**

`farmSharedDir.path` (`internal/gatecli/farmrun_integration_linux_test.go`)
- **`fill` nil (`farmCaches`):** makes the directory and skips the fill, as before. Correct.
- **`MkdirTemp` fails:** `fill` is not called, `d.err` is kept, and every caller stops with `t.Fatalf`. Correct.
- **`fill` fails, for example with no `go` on PATH:** `d.err` is kept, so every later caller fails with the cause and none gets a half-filled path. The leftover directory lies in the run directory and is removed with it. Correct.
- **Concurrent first calls:** `sync.Once` holds the others until the fill has ended. Correct.

`linkInstalledGo`
- **`go1.26.8` with root `/usr/lib/go-1.26`:**
  - The link is `<dir>/lymfarm-go/go1.26.8`, the path `toolchainDir` and `binaryIn` build.
  - `isRegularFile` follows links, so the Hello lists the version and `sendsToolchain` is false. Correct.
- **Empty `dir` argument:** the read uses the test process's directory and the listener uses the prime. Both pin `GOTOOLCHAIN=local`, so both report the go on the inherited PATH whatever the go.mod says. Correct.
- **Development version that fails `version_pattern` (`internal/langtable/languages.yaml:49`):** the link is ignored and the listener offers the toolchain as before. No regression.
- **`CallerToolchain` error:** returned unchanged. Correct.
- **`CreateDirLink`, parent missing:** `prepareLink` creates it with mode 0755 (`internal/fslink/fslink.go:45`). Correct.
- **`CreateDirLink`, link already there:** cannot happen, since the directory is new. Any error is returned.

Effects through the link on the real installation
- **`storeToolchain` for a version already held:** `openToEveryUser(target)` walks from a symlink root, and `WalkDir` uses `Lstat` there, so the callback returns without a chmod. Correct.
- **`storeToolchain` replacing a target without its program:** `os.RemoveAll` removes the link alone. Correct.
- **`removeToolchainStaging`:** matches only `.incoming-*`. Correct.
- **`removeRunDirectory` (`internal/testkit/testmain/main.go`):** chmods only entries where `entry.IsDir()` holds, which a symlink fails, then removes the link. Correct.
- **`makeTreeOwnerWritable` (`internal/lymtemp/sweep.go`):** uses `Lstat` and `entry.IsDir()`, so it never follows a link. Correct.

`sharedFarmFlags`
- **`false, false`:** both flags, as before. Correct.
- **`false, true` (Python and .NET rigs):** the toolchains flag only. Correct.
- **`true, false` (worktree flows):** the caches flag only, so `serveOptions` puts the parent at `<testRoot>/toolchains` (`lymnet/farmserve/modes.go:482`). It starts empty, so the toolchain is sent. Correct.
- **`true, true`:** a nil slice, which `slices.Concat` accepts. No caller uses it.

`startServer` with `ownToolchains`
- **`TestFarmWorktreeFlowsOnOneLiveFarm`:** the field is set before `startFarm`, the rig's only server start. Correct.
- **Cleanup:** the test root's removal is registered before the server's end, so it runs after it. Correct.

`TestUntilStop_EnvelopeCurrency`, `w.exits.Wait()`
- **Spawned rows:** `Add(1)` runs inside `Spawn`, before `wait()` returns. `Done` runs after `runDetached` returns, which is after the pid file's removal (`internal/shedverbs/loop.go:434`) and the lock's release. Correct.
- **Delivered row and both in-process rows:** the counter is zero, so `Wait` returns at once. `runLoopInProcess` has ended before the waiter looks. Correct.
- **Hang:** the script ends by itself, and the existing cleanup already waits on the same group. No new hang.

**Tool calls (1)**
- I read `internal/lymtemp/sweep.go`, `internal/testkit/testmain/main.go`, `prepareLink` in `internal/fslink/fslink.go` and the `version_pattern` rows. My context showed only the grep lines of the two chmod sites, and neither the body of `prepareLink` nor the Go version pattern.

I created no throwaway repository.
