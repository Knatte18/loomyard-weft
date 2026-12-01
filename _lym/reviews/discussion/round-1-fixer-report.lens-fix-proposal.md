```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge each reviewer proposal the fixer carried out (fix-proposal lens).

**Findings**

1. **MEDIUM**: D7's lock-interleaving bullet (F7) names a step that can't be done for two of its three locks.
   - The fix tells each test to wait "until a lock-wait test hook shows the verb blocked on the lock after its pre-lock phase".
   - The only such seam is `lockWaitHook`. It fires only inside `acquireHookedLock` (`internal/fabricengine/merge.go:39-43`), which takes the weft write lock for merge, pull and replay. `AwaitLockWaitForTest` (`internal/fabricengine/export_test.go:1079-1082`) documents the same scope.
   - The pair push lock (`HoldPairPushLock`) has no wait hook. Neither does `gitrepo`'s `HoldRemoteRefs` (`internal/gitrepo/remoterefslock.go:29`), and that package can't reach a fabricengine hook at all.
   - D7 also requires the tests to drive only API that exists on the before side, where neither hook exists. So the deterministic ordering holds only for the records write lock.
   - The record should either add those hooks in the card that adds D7's tests, before the before-side measurement, or limit the named locks to the ones with a wait seam.

2. **MEDIUM**: D1's Git-processes row and its criteria (F4) contradict D1's engine `tier1` time target of at most 40 s.
   - Every verb call now gets its own `GIT_TRACE2_EVENT` directory, "set for that call alone in a test that does not call `t.Parallel`", and the count covers all of D7's broad tests.
   - That forces every D7 broad test to run serially within the run that `tier1` times.
   - The 40 s target rests on parallel fixtures; serial real-repository tests add up their run times.
   - The record doesn't say whether the trace measurement is a separate run from the timed `tier1` run, so the two targets now pull against each other.
   - (`gitexec` builds the child env from `os.Environ()` at `internal/gitexec/gitexec.go:380`, so the per-call env variable does reach git; the method works, but only serially.)

3. **MEDIUM**: The F3 fix's Open risk says the plan "finds the rest among the helpers D3 and D4 leave dead". That source is already counted.
   - The Notes list "wrapped helpers left dead, about 2k" inside the 14.5k–16.5k engine estimate.
   - So the 0.6k–2.6k gap to the 17,084-line cut has no named source left.
   - The new rule "a landing short of any D1 target fails that target's criterion" then sets a criterion the record's own estimates don't reach.
   - The review-format aggregate rule asks for a `decision` here: accept the reachable figure, or keep the bar and name what is given up to reach it.

4. **LOW**: D7's add item (F2) sets `core.hooksPath` "on a repository", which reads as repository-local config.
   - D2's new rationale for keeping the hooks path a git read is that `core.hooksPath` "may come from global or system config".
   - A local setting is exactly what go-git's `Repository.Config` already reads. So the test wouldn't catch a regression to an in-process local-only read, the failure F2 was about.
   - To pin that, the case needs the setting in global config, for example through `GIT_CONFIG_GLOBAL`, which is also non-parallel.

I created no throwaway repositories.

Tool calls:
- Read `export_test.go:1066-1100` and grepped `lockWaitHook`: I needed to know which locks the lock-wait seam the fix relies on actually covers, and my context lacked that.
- Read `merge.go:32-50`, `HoldRecordsWriteLock`'s lock call and `gitexec`'s env lines: I needed to confirm where the hook fires and whether a per-call env variable reaches git.
