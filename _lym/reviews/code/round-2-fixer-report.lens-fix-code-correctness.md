```yaml
lens: fix-code-correctness
outcome: reported
```

Task: self-check of this round's F1 and F4 code changes through the fix-code-correctness lens.

Functions and branches walked:
- `resolveLaunchAccount`, new `resume` branch: record decides, record absent or unusable with a told worktree, and with no worktree. The `settleRow`, `unboundAccount` and `accountLaunch` failure paths are unchanged.
- `Claude.Prepare`, which passes `resume`. The status line's kind and model come from `spec`, not from the zeroed `launch.session`. The other `launchRequest` builders (`resumeConfigDir`, the open path in `command.go`) leave `resume` false and behave as before.
- `startReady`'s three early returns and `clearEveryAccountWait`. A `ReadState` error now propagates. A missing record clears nothing.
- `tick`'s new `else` branch (anchor move, adopt hold, standing catch-up). It writes only when a wait is recorded.
- The new tests: the parent's red check showed the F1 test and the four new dobby rows failing with the code broken. The `beam.max_runs` filled-by-runs row covers the older loop-end clear.

Findings:

1. **LOW**: the new sentences in `accountenv.go` (`resolveLaunchAccount` doc, "so the launch runs on the account the transcript was carried to") and `claudeengine/doc.go` ("at the transcript read and at the launch, so both land on one account") claim more than the code holds for an engine told no hub board directory.
   - There `resumeConfigDir` (`resume.go`, `if c.dirs.Board == ""`) makes no pick. It returns `knownConfigDirs()[0]` for the carry and the check.
   - `resolveLaunchAccount` still picks over the registry (`unboundAccount`, or `settleRow` for a told worktree), so the two can differ.
   - The behaviour predates this fix, and I did not establish that a boardless engine ever resumes in production. Only the unqualified wording is new; limiting it to an engine told a hub board directory would make it true.

No broken caller, wrong result or test that passes with its defect in place found.

Further tool calls: none.
