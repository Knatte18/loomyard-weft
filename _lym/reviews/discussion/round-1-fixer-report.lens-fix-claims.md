```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: I checked each sentence the fix added or rewrote that states a fact about the code against HEAD (`ffbdc9460`, which is also the merge base).

**MEDIUM — the fix's new `internal/orchengine` sentence in D2 overstates how the package is tested**
- **Changed text:** "every test of it is `tier0` and reaches its rules through `Watcher.Tick` over the `watchEnv` fakes, never through a real hub, a spawned process, git or a watcher loop"
- **Summary:** Some tests do drive the watcher loop, and many don't go through `Tick` at all, so the claimed reason for moving no family is false as written.
- **Evidence:**
  - `internal/orchengine/watchloop_test.go:52-310` holds tests that drive `e.w.Run(ctx, …)`, the watcher loop itself, with a real `lock.FileLock` (`holdWatchLock`, `:40`). Examples are `TestRun_StopsAtErrorCap`, `TestRun_SuccessfulTickResetsErrorCount` and `TestRun_ChecksTheBinaryOnlyAtARestartSafeTick`.
  - The error-cap and restart-safe-binary-check rules are reached only through that loop. D2's own criterion says such a rule moves.
  - Many test files never call `Tick`: `config_test.go`, `prompt_test.go`, `state_test.go`, `resumecontext_test.go`, `launch_test.go` and `cleanup_test.go` call their functions directly.
  - The sentence needs to either name the loop-only rules and say why they stay, or narrow the claim to the trigger, compaction and restart rules.

**LOW — the D2 description of `recordUsageLimit` is imprecise**
- **Changed text:** "`internal/orchengine/usagelimit.go#recordUsageLimit` is already a function over `State` alone"
- **Summary:** The function takes more than `State`.
- **Evidence:** `internal/orchengine/usagelimit.go:28` is `func recordUsageLimit(st *State, limit shuttleengine.UsageLimit, now time.Time) (ended bool)`. It takes the limit and the time as well, changes `st` and logs. It touches no hub, process or git, so the conclusion holds, but "over `State` alone" is false.

**Claims that hold:**
- `starthost_test.go` is built on unix alone (`//go:build unix`).
- `pipeDial`, `callerPair` and `awaited` are where the fix says they are.
- The `_linux` integration files carry no `//go:build` line, so the filename suffix is their only constraint.
- The seven keep-marked tests are named correctly, and `prerunseams_test.go` has no marker.
- `TestCLITree_EveryCommand` calls `t.Chdir`.
- `TestFileLength_FailuresNameTheFix` has no marker.
- `latestCost` holds the cost, `Host` and `Measured` start (`report.go:331`, `:501-504`).
- The gate report shows only `tier: 2` rows with `latest: null`.
- `test-growth-guard`'s `TestCounts` doc matches what the fix says about the count.

I created no throwaway repositories.

Tool calls:
1. `git log` of HEAD and merge base, plus `Tick(` counts per orchengine test file: I needed to know whether HEAD is `ffbdc9460` and how orchengine tests reach their rules.
2. `watchloop_test.go`'s helpers and orchengine's real-substrate use: my context lacked these files.
3. `watchloop_test.go`'s test functions and loop calls: to confirm that the tests drive `Watcher.Run`.
4. Helper names in the farmserve `_linux` integration files and their build lines: to check the D3 claim about `_linux` support helpers.
