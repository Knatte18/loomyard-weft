```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes, one concrete case at a time.

**Cases run**

- **`CheckHostGit` with a nil check**: it falls back to `checkHostGitStart`, then `openHostGitUnder`, then `Close`. Correct.
- **`CheckHostGit` with a policy that is not approved**: `check` returns `ErrRefused`, which gets wrapped with `HostGitRefusal(configDir)`. `h.Close()` is joined in, so the stage directory is removed and the lock released. Correct.
- **`CheckHostGit` with no `grants.yaml`**: `ForHostGit` returns `HostGitRefusal`, which does not match `ErrRefused`, and `h.Close()` is joined in. Correct, and it matches what `OpenHostGit` does.
- **`CheckHostGit` when `makeStageDir` fails**: `openHostGitUnder` returns before `h` exists, so nothing leaks. Correct.
- **`CheckHostGit` when it passes but `Close` fails** (stage directory removal or lock release): the error is returned, so the session is refused for a cleanup failure. Wrong attribution, see F2.
- **`CheckHostGit` on a worktree with no git data**: `dotgit.Read` fails with "find the git data". See F1.
- **`CheckHostGit` on the prime**: it returns "prime worktree" as an error. It is never reached for a session, because `checkStart` refuses the prime first (`tenter.go:206`, `tenter.go:218`) and both callers return on that error before `checkHostGit`. Correct: the prime's own refusal and its way forward still win.
- **`openHostGitAt` after the refactor**: same behaviour as before, with `tenting.Look()` and the `CheckLine "true"` start. Correct.
- **`checkHostGit` with an empty `BoltDir`**: returns nil. Correct.
- **`checkHostGit` inside a tent**: returns nil. Correct, and it matches `outsideTentGuards`.
- **`checkHostGit` with `seams.check` set**: the adapter calls it with nil paths and drops the `Check` value. Correct for the tests; production passes nil and gets the real start.
- **`checkHostGit` when the second check start times out**: the inner text carries "way forward: run the same command again once the machine is less busy", and the outer wrapper adds "since the host runs its commits under the hub's host git policy". The cause is misattributed, see F2.
- **`checkHostGit` when tenter cannot start at all** (not `ErrRefused`, not timed out): `fabricengine` returns the raw error with no way forward, and the wrapper blames the policy. See F2.
- **`checkTenterStart`**: `checkHostGit` runs after `checkStart` succeeds, on error it returns zero values, and no session is created. Correct for launch, `lym shuttle open` (`open.go` removes `sessionDir`) and relaunch.
- **Restart into tenter** (`TentingChanged` and `tenterAcceptsRestart`) goes through `checkSessionStart`. On a refusal the session keeps running, the parent is told once and the check is retried after `tentingCheckEvery`. Correct.
- **`reviveLine`**: `checkHostGit` runs after `checkStart` and returns `revivalStartsNothing`. `reviveRecordingTented` returns before any record write, so nothing is replayed or marked. Correct.
- **Code run** (`codeRunConfinement`): it never calls `checkHostGit`. Correct.
- **Each refusal path's state**: the stage directory is removed and the lock released on every failure path in `openHostGitUnder`. Correct.

**Findings**

- **F1 — LOW, design** — `internal/shuttleengine/tenterreach.go:165-180`. In a hub, a tented session whose worktree root holds no git checkout is now refused, and it was not before. The guard tolerates such a worktree (`tenterreach.go:60`, `tenterreach.go:117`: `ErrNotRepository` → continue). `CheckHostGit` fails on it in `openHostGitUnder` ("find the git data", `hostgit.go:141-143`). The wrapper then says the start is refused "since the host runs its commits under the hub's host git policy", which is not the cause, and no way forward is named. The diff had to add `linkedCheckout` to `TestRevivalLine`, whose pane directory "has no git data" in its in-hub cases, to keep them passing (`tenter_test.go` diff, lines 494-504). I found no production start in a hub with a non-git worktree root, so the effect is limited to the misleading text and an unintended refusal. Fix: skip the check when the worktree root holds no git checkout, as the guard does (`dotgit.ErrNotRepository`), or name the real cause.
- **F2 — LOW, design** — `internal/shuttleengine/tenterreach.go:176-177`. The wrapper puts every `CheckHostGit` error down to the host git policy. That includes a timed-out check start, a tenter that cannot start (whose error from `fabricengine` carries no way forward, `hostgit.go:170-178`), a stage directory that cannot be made or locked (`makeStageDir`), and a `Close` failure after a passing check (`hostgit.go:120-124`). For these the operator is pointed at the policy, while the real cause, such as a busy machine, an unrunnable lym binary or an unwritable state directory, sits only in the inner text. A `Close` failure after a passing check also refuses the start for a cleanup error. Fix: keep the policy wording only for `ErrRefused` and the missing-policy refusal, and give the other errors their own cause and way forward, as `checkStart` does (`tenter.go:209-217`). A `Close` error after a passing check should be logged, not used to refuse the start.

No tool calls made; no throwaway repository created.
