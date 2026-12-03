```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix's code changes (F1, F4, F6–F9, F11) for correctness through the fix-code-correctness lens.

Findings:

1. **LOW**: `connection.endRun` / `runSession.run` (F6), no test for the new `!emptied` branch.
   - Summary: nothing fails if `|| !emptied` is dropped. The only changed test closure ignores the flag (`release: func(bool) {...}` in `runsession_integration_linux_test.go`). The branch guards run state, because a follow-up run would start in a directory holding stale files or lacking its work directories. The rubric lets this pass only when no state is corrupted, so I raise it.
   - Evidence: the F6 commit touches only `runsession.go`, `connection.go` and that closure.

2. **LOW**: the caller hangs after a released lease (F6 consequence).
   - Summary: when `endRun` releases a lease because `!emptied`, the run's own `sendRunEnd` still goes out with a result. The caller then believes its lease is held and sends a follow-up `RunStart`. `startRun` ignores it (`run == nil`, `connection.go:377`), so no `RunEnd` arrives.
   - Consequence: the caller's wait is bounded only by `allowance`, and ends as "the farm sent no result within …" with no verdict, rerun locally. The result is correct but slow. Replying with an empty `RunEnd` for an unknown lease in `startRun` would end it at once.

3. **LOW**: F7 `discardBroken` can fail runs that already hold a grant.
   - Summary: it removes the whole store when `active <= 1`. A lease granted earlier with `answer.Trees` naming a tree in that store then sends no pack for it. Its `checkOut` fails in `CheckOutTree`, `discardBroken` runs again, and the run ends with no result, rerun locally.
   - Consequence: this is self-healing, because the next grant lists no trees, so it only costs one extra local rerun. It is the same exposure a trim already has.

Checked and holding:
- **F1**
  - `info` is nil only in the `!present` case, which is the first case in the switch.
  - A directory in place of a file counts as removed.
  - A staged new file is caught by the `--cached` listing.
  - A gitlink is skipped in both listings.
  - The `hash-object --stdin-paths` count check and the unsafe-path bypass both hold.
- **F4:** the Glob path is built the same way as the existing `serverRoot/ramRoot` stat. The held-list assertion would fail on a whole-tree fallback, since no store directory is made. Only the `gone.txt` assertion was red-checked, and it is also satisfied by a whole-tree fallback, so the held assertion is what covers that.
- **F7**
  - `active` is incremented before `open()` and decremented by `defer`.
  - `discardBroken` takes `mu` while `checkOut` does not hold it, so there is no deadlock.
  - Concurrent checkouts only lose their list.
- **F8**
  - The pack bound check sits before the request assignment, and `delta = treeDelta{}` clears `BaseTree`, `PackBytes` and `Removed`.
  - `maxPackBytes` had no other users.
- **F9**
  - `sentBase` is set only when `finished`, and `rerunOnFarm` is reached only with a verdict, so the base was stored on the farm.
  - `followUpLease` clones `Trees`, so the lease's own answer is not mutated.
  - The embedded `Run` and `Release` delegate to the real lease.
  - `nil` `MissingModules` goes through the same path as a normal first run with nothing missing.
- **F11:** `[fd7a::1]` becomes `fd7a::1` and passes the port check. `[fd7a::1]:80` still ends in `]`-less text and is refused. A lone `[` is untouched.
- **Callers:** the only `release` closures are `connection.go` and the one test, and the only `endRun` caller is the `release` closure in `startRun`.
- **Added tests:** the follow-up lease test asserts `Trees`, `MissingModules` and `Machine` per row, so a break in the tree ordering would also fail it.

Tool calls: none; my context already held every changed file.
Throwaway repositories created: none.
