```yaml
lens: guard-reach
outcome: reported
```

Lens guard-reach: whether each guard, refusal or branch the cards add can be reached, and whether a guarded site recurs unguarded elsewhere.

**Findings**

1. **MEDIUM — Card 2 (`decideGateBoundary`'s facts): filling the facts as written indexes the gate list at `-1` on the common path.**
   - Card 2 has `Run.handleGatedBoundary` fill "the failing entry's index (`-1` for none)… and that entry's failure count and attempts".
   - `evaluateGate` leaves `gateFailedAt` at `-1` after every pass and every pending result (`internal/shuttleengine/wait.go:1849-1850,1950`).
   - Today the code reads `run.gateFails[failed]` and `run.gate[failed].Attempts` only after the `failed < 0 ||` short-circuit (`wait.go:650-651`).
   - So a fill done before deciding panics on the pass and pending paths, the commonest states of the boundary.
   - The card must say that the count and attempts are filled only for `failed >= 0`, and are zero otherwise.

2. **MEDIUM — Card 4 (`limitAsksSwitch`): the covered-run check would apply to a site that has none today.**
   - Card 4 puts "no pause covers the run" into `limitAsksSwitch`, which both callers use.
   - `Run.switchAtLoadLimit` never checks `run.covered` (`internal/shuttleengine/accountrelaunch.go:57-76`). Only `switchAccountAtLimit` does (`accountrelaunch.go:156`).
   - If the load-turn caller fills `covered` from `run.covered`, a covered load turn stops asking the switch, which is a change of behaviour D2 forbids.
   - The card must state that the load-turn caller passes `covered` as false, or keep that check out of its facts.

3. **MEDIUM — Card 13 (plugin-hook rows): skipping rows on Windows does not stop the moved helper from breaking the Windows compile.**
   - The card skips the plugin-hook rows on Windows inside the loop, and moves `pluginHookDeadline` and `requireProcessGone` into `hookcmd_integration_test.go`.
   - `requireProcessGone` calls `syscall.Kill` and `syscall.ESRCH` (`internal/shuttleengine/claudeengine/pluginhook_integration_test.go:93,104`). Those exist only because that file builds `//go:build !windows` (line 1).
   - `hookcmd_integration_test.go` has no build constraint (lines 1-6), so after the move the package's test build fails on Windows.
   - The fix: keep the process check in a `!windows` file (a `_unix` support file, for example), or give the target file the constraint.

4. **LOW — Card 11 (`sliceReason`): the order of the unstatted check and the short-file check is not fixed.**
   - Today the short-file reason returns before any stat (`claudeengine/batchingnudge.go:504-509`). The card now stats before that check and lists "unstatted → `""`" beside the short-file arm.
   - If `sliceReason` checks the stat first, a short file whose stat fails stays silent instead of firing.
   - The card must order the count arm before the stat arm.

**Other guards: reachable**
- **Card 2:**
  - `gateEntrySpecProblem`, `gateEntryStateBefore` (off, not reached, let through) and `gateResultState`'s four contract problems are all reachable from `evaluateGate` (`wait.go:1841-1915`).
  - `heldRepromptCount` reset and bound are reachable (`wait.go:675-687`).
  - `gateRecheckDueAt` is reachable from both callers (`wait.go:425,435`).
- **Card 3:** every `chooseTurnEnd` arm is reachable. Computing `unawaitedShellsPastBound` without short-circuiting only reads (`wait.go:1301-1312`).
- **Card 4:** the failed-switch, relaunch, declined-relaunch and nothing-moved arms are reachable. The declined arm only occurs in `switchAccountAtLimit` (`accountrelaunch.go:176`).
- **Card 16:** every `sliceReason` arm is reachable (`codexengine/batchingnudge.go:533-563`).
- **Card 17:** the did-not-run arms are reachable: a context that ended, an error that is no exit error (missing binary) and a negative exit code (signal). The cannot-start arm is reachable with and without output (`codexengine/sandbox.go:46-54`).
- **Card 19:** the non-parallel table guard is reachable. The env rows set process-global state, so the guard is needed.

**Tool calls**
- One Bash call read `wait.go:1299-1330` (`unawaitedShellsPastBound`) and the header lines of `hookcmd_integration_test.go` and `pluginhook_integration_test.go`. My context lacked their bodies and build constraints.
