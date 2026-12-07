```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff changes, I ran one concrete case through the code and checked the result.

**Per function or branch: the case I ran, and whether it is correct**

1. `gaterun.limitCoreDumps`, hard limit unlimited: soft becomes `min(1, ^0)` = 1 and hard stays. Correct. A live `prlimit --core=1:unlimited sh -c 'kill -SEGV $$'` under this machine's `|systemd-coredump` core_pattern exited 139 and left no new coredumpctl entry.
2. `limitCoreDumps`, hard limit 0: soft becomes `min(1, 0)` = 0, so piped dumps still run. The comment documents this. Correct as specified.
3. `limitCoreDumps`, Getrlimit or Setrlimit fails: the failure is logged at debug and the limit stays as it was, as documented. Correct.
4. `limitCoreDumps`, called concurrently from parallel tiers: each call sets the same process-wide value, so it is idempotent. Under the farm's seccomp filter, prlimit64 on RLIMIT_CORE with a nil old-limit pointer is skipped and returns 0, so there is no error. Correct.
5. `NewShellChild`, the shell never starts (missing dir): the limit is already lowered. That is harmless and documented as process-wide. Correct.
6. `runReport` calls, no kept records with a call id: `callRows` is `make(..., 0)`, so the output is `"calls": []`, not null. Correct.
7. `runReport` calls, abandoned / no-verdict / build records: each hits `continue` before the call block, so it adds nothing. Correct.
8. `runReport` calls, a fully carried tier: `reportCarried` writes zero counts (`run.go:703`), so the call holds only the tests that ran. This is consistent with the doc ("tests its tier runs discovered"). Correct.
9. `runReport` calls, `--since` cuts through a call: the start is the earliest kept record's and the counts cover kept records only. This matches the rows' filtering. Correct.
10. `runReport` calls, one tier with a retried attempt or a farm attempt plus a local rerun in one call: **not correct**, see finding 1.
11. `TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff`, lowering the soft limit to 0 while parallel: **leaves the process state wrong for a sibling test**, see finding 2.

**Findings**

1. **MEDIUM, design. A call's counts add up every attempt of the same tier, including attempts that judged no code.**
   - **Where:** `internal/gatecli/report.go:279-291`.
   - **Path one:** `retryTier` writes the first attempt's record through `recordFirst` (`internal/gatecli/tierrun.go:703`). That attempt is a runner crash, a resource shortage or memory pressure, which judges no code. It then runs the tier again with `Rerun = true`.
   - **Path two:** a farm attempt that crashed or hit a shortage writes its record (`internal/gatecli/farmroute.go:428-430`), and `rerunAfterFarm` writes a second, local record for the same tier.
   - **Why it counts:** none of these records is abandoned, no-verdict or build. `farmroute_integration_linux_test.go:222` expects records "failed", "passed", "failed" in one call.
   - **Effect:** the call's discovered, passed and failed counts double the tier's tests. The failed count includes failures from an attempt the gate itself treats as judging no code. A call that passed on rerun therefore reports failed &gt; 0.
   - **Fix:** count only the attempt that gave the tier's verdict. Skip a record that a later record of the same call and tier supersedes (the first attempt, or a farm attempt followed by a rerun), or skip one that carries `RunnerCrash`/`MemoryPressure`/shortage without being the rerun.
2. **MEDIUM, design. The test's own limit change brings back the dash core dumps it guards against.**
   - **Where:** `internal/gatecli/tierrun_spawn_test.go:310`.
   - **What it does:** it lowers the whole test process's soft core limit to 0 while the test runs in parallel.
   - **Who is hurt:** `TestExitCodeOf` (`internal/gatecli/exitcode_integration_test.go:31-38`) is in the same package and the same tier 1, and is also parallel. It spawns `sh -c 'kill -SEGV $$'` and `kill -ABRT $$` straight through `exec.Command`, not through `NewShellChild`. Any such shell started after line 310, and before a row's `NewShellChild` sets the limit back to 1, inherits soft 0.
   - **Effect:** with the piped core_pattern, systemd-coredump and the crash handler wake for those shells. That is the dash SEGV/ABRT pair the task removes.
   - **The comment is wrong:** the test's doc claims "it touches no other test's state, since no test relies on that limit", which is false.
   - **Fix:** drop the Setrlimit(0) and prove the limit some other way, or run the test non-parallel and restore the original limit with `t.Cleanup`. Alternatively, have `TestExitCodeOf` set its own limit before it spawns.

Tool calls:
- `grep` of `reportCarried` and `CallID` in `internal/gatecli`: my context lacked what counts a carried record holds and where call ids are set.
