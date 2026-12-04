```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, find the test that would fail if it broke.

**Per critical behaviour, the test that pins it:**

1. **A start removes leftover staging directories only when no other live server holds the parent's live lock.** This guards against data loss: a distribution another server is still unpacking.
   - Pinned by `TestRun/AStagingDirectoryStaysWhileAnotherLiveServerSharesTheToolchainParent` in `internal/farmserve/serve_test.go:436`.
   - The two existing rows pin the sole-start sweep: `AGoStagingDirectoryAnEarlierServerLeftIsRemoved` and `ADotnetStagingDirectoryAnEarlierServerLeftIsRemoved`.
   - The condition `os.IsNotExist(err) != !tt.liveServer` at `:463` checks what each row's name says:
     - With `liveServer=false`, it errors unless the directory was removed.
     - With `liveServer=true`, it errors if the directory was removed.
   - The new row covers a behaviour no other row covers, so it is no duplicate.
2. **A serving server holds the live lock shared for its whole serve, so a later start beside it does not sweep.** This is the board entry's guarantee itself.
   - No test pins it.
   - The new row's live-server stand-in takes the lock in the test, so it never checks that `Run` itself takes and keeps the lock.
   - The `gatecli` integration flows (`refuseASecondFarmAndDrain` sharing `r.testRoot`, and the servers sharing `sharedFarmToolchains`) would only hit a break by timing. They are not a test that fails when the lock is dropped.
3. **The check that a version is kept, and the keeping of it, are one step across servers that share the parent (the store file lock).** A break deletes a distribution another server just kept and runs from.
   - No test pins it.
   - `TestStoreToolchainKeepsADistributionOnlyWithItsProgram` in `internal/farmserve/toolchainstore_test.go:19` is unchanged since the base. It covers only the sequential check: a kept version with its program stays, and one without it is replaced. It never covers two keeps at once.
4. **`-test-toolchains` replaces the toolchain parent only under `-test-root`.** This is a test-only flag and not a critical behaviour, so its missing test is no finding.

**Narrow tests the diff adds that one broad test could hold:** none. The diff adds one row to the existing table in `TestRun`, not a new test.

**Findings:**

- **F1. Severity:** MEDIUM. **Class:** design. **Location:** `internal/farmserve/serve.go:241` (`serveHeld`, `defer holdToolchainParent(opts.ToolchainParent)()`).
  - **Summary:** No test fails if a serving `Run` stops holding the toolchain parent's live lock shared, which is the half of the guarantee that keeps a later start from sweeping this server's unpack.
  - **Evidence:** `internal/farmserve/serve_test.go:441-447` takes the shared lock in the test itself. `serve_test.go:410-425` shows a `TestRun` subtest that already observes `Run` mid-serve through a `greeted` channel.
  - **Fix:** In `TestRun`, add a row or assertion that while `Run` serves (after `greeted`), `lock.TryAcquireWriteLock` on `&lt;parent&gt;/lymdirs.FarmToolchainLiveLockName` reports not acquired. It reports acquired once `Run` has returned.
- **F2. Severity:** MEDIUM. **Class:** design. **Location:** `internal/farmserve/provision.go:631-637` (`storeToolchain`, store lock).
  - **Summary:** No test fails if keeps by two servers that share the parent stop taking turns, a break that removes a distribution another server just kept and runs from.
  - **Evidence:** `internal/farmserve/toolchainstore_test.go:19-77` is unchanged from `e23b64b96` (verified with `git show` plus `diff`), and it holds only sequential rows. A grep of `internal/farmserve/*_test.go` finds no use of `FarmToolchainStoreLockName`.
  - **Fix:** Add a row to `TestStoreToolchainKeepsADistributionOnlyWithItsProgram`:
    1. The test holds `lock.AcquireWriteLock(&lt;toolchains&gt;/lymdirs.FarmToolchainStoreLockName)`.
    2. It starts `storeToolchain` in a goroutine and asserts that the version directory is not yet created.
    3. It releases the lock and asserts the distribution is then kept.

Tool calls:
1. Grep of the farmserve tests for the new lock names and concurrent-keep tests: the context lacked the package's test inventory.
2. Grep for the farmserve test files that call `storeToolchain`: I needed to find which test covers keeping a toolchain.
3. Read `toolchainstore_test.go` and diffed it against the base: the context lacked the store test and whether the diff changed it.

I created no throwaway repository.
