```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set.** Each change, what reads or asserts it, and whether the diff leaves any of it wrong.

**Per change, the set found:**

1. **`gitrepo.SetRemoteRefsWaitHook` and the hook call in `HoldRemoteRefs`** (`internal/gitrepo/remoterefslock.go:24-56`).
   - Its only caller is `AwaitLockWaitForTest` (`internal/fabricengine/export_test.go:1068`). Covered.
   - The dead-code guard's allowlist has its entry with a reason naming the tests it serves (`cmd/lym/testonlycode_linux_test.go:66`). That matches `PATTERN-test-only-code`'s rule for a setter that writes its own package's state. Covered.
   - `gitrepoPinnedRunBoundMethods` does not apply: the setter runs no git. Covered.
   - `PATTERN-gitrepo-client-boundary`'s remote-refs section is unchanged; production behaviour stays the same while the hook is nil. Covered.
   - Every `HoldRemoteRefs` caller (fetch, pull and push through `withRemoteRefs`) now fires the hook. Only a registered path is signalled, and each test's lock path is its own. Covered.
   - No `doc.go` or `.md` names the hook. Nothing to update.
2. **`signalLockWait` in `acquirePushLock`** (`internal/fabricengine/pushanchored.go:129`).
   - It reaches `HoldPairPushLock` (`pushanchored.go:155`), the coalesced pair push (`pushanchored.go:402`) and `CoalescePushBothAt` (`coalesce.go:105`).
   - Existing tests that register a push-lock path take the lock with a raw `lock.AcquireWriteLock`, never through `HoldPairPushLock`. A test's own hold therefore never fires the signal it waits on. Checked: `boltpullfirst_integration_test.go:209-214`, `pull_integration_test.go:317-322`, and `takeoverrun_integration_test.go:202`, which only checks the lock is free. Covered.
   - The board push lock still signals through `acquireHookedLock` (`pushclassified.go:1132`). The board's `repo.Fetch()` comes earlier (`pushclassified.go:1125`) and now fires the remote-refs hook, but on a different path, so it never matches a registered push-lock path. Covered.
3. **The `lockWaitHook` and `AwaitLockWaitForTest` doc comments** (`merge.go:31-32`, `export_test.go:1055-1056`). Both now describe accurately where the hook fires. One NIT below.
4. **Removed `AddSnapshotForTest` and `PruneSnapshotForTest`** (`export_test.go`). No caller is left in `.go`, `.md` or `.yaml` files. Covered.
5. **Deleted and renamed tests.** Their names survive only in `docs/benchmarks/test-redundancy.md:661,693,941,978,1023,1027`. That file is a measurement report, so going stale there is expected. Covered.
6. **Declared PATTERN changes.** The directive declares none, and the diff touches no `PATTERN.md` or `pattern/` file. Nothing to land.
7. **Commit messages.**
   - `f25b4798d` says the hook fires before a pair push waits, and that gitrepo calls its own hook before any wait on the remote-refs lock. The diff bears this out.
   - `35a117987` describes the rig, the lock tests, the flows and the deletions. Its claims match the diff, except the cap's figure, which the code-tests lens owns.
   - No `Pattern-Departure:` trailer, no `Loosened-Check:` trailer, and no tooling names.

**Findings:**

- **NIT, consistency.** `internal/fabricengine/merge.go:31-32`: the `lockWaitHook` doc comment lists the locks that signal it ("the weft write lock of a merge verb, the locks of a pull or a replay, the board's push lock and a pair's push lock"). That list goes stale whenever a call site is added, as this diff shows by having to extend it. Meanwhile `AwaitLockWaitForTest`'s comment (`export_test.go:1055-1056`) was made generic, so the two comments now follow different styles. Evidence: diff 003 lines 431-434 and 366-369. Fix: name the group ("a lock a verb signals its wait on through the package") instead of the members.

No other findings.

**Tool calls:**
1. Grepped the `acquirePushLock`, `acquireHookedLock` and `signalLockWait` sites, and docs naming the hook. My context lacked the push-lock callers beyond `pushanchored.go` and any doc mentions.
2. Read `pushclassified.go:1120-1140` and the push-lock-registering tests in `boltpullfirst`, `takeoverrun` and `pull_integration`. I needed to check whether the new push-lock signal fires for a test's own hold.
3. Grepped references to the deleted tests and helpers across `.go`, `.md` and `.yaml`. My context lacked their remaining references outside the diff.

I created no throwaway repositories.
