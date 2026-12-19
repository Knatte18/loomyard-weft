```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals the fixer carried out. F7 is excluded because it was fixed differently.

**MEDIUM: keeping the open-PR step's dry run dropped (F2), and the `summary.md` line "The `--remote` without `--apply` step holds that the flag alone deletes nothing."**
The line is not true for the task-branch sweep, and nothing now catches a CLI dry run that deletes task branches on origin.
- `cleanup.go` passes `apply` to the sweep separately, at `sweepRemoteTaskBranches(ctx, top, l, apply)`.
- Concrete break: pass `true` there instead of `apply`.
- `CleanupRemoteAloneWithoutApplyDeletesNothing` cannot catch it. That step stubs no open-PR lookup, so `listOpenPRHeads` on a path origin should error and skip the sweep (inferred, not run). Also, no landed managed branch exists on `h.CodeBare` yet, since the first `landedManagedBranch` call comes in the next step. The step creates only a weft branch.
- `CleanupRemoteKeepsAnOpenPRBranch…` now runs only `--apply --remote`.
- The base tree's dry run in that step, with stubbed heads, asserted `gone-landed` and `squash-merged` stayed on origin.
- The lower rows (`NoApplyDeletesNothing` in `fabriccore`) take `apply` as given, so they do not cover the CLI mapping.
- A break here deletes branches on origin during a dry run. The review's Rejected bullet on the cleanup dry runs rests on the same wrong premise.
- Fix direction: restore a `cleanup --remote` run with the stubs in that step, asserting the landed candidates stay on origin. Correct the summary line to match.

**LOW: the restored `PushesOffStillOff` row (F4).**
The row does not pin the early return the finding said made it a distinct path.
- Remove `options.SkipPush` from `landingstands.go:44`. The row still passes, because `seedLandedEntry(..., StatusDone)` means `unrecordedLandingStands` holds nothing either (its contract: a commit counts only when the board entry is not done).
- The fixer's red check used a different break (`SkipPush` returns true), which does not show the row catches the removal.

**LOW: `cli_test.go`, `RequireCloneMadeWorktreeEvent` moved above the error check (F10).**
If `CloneAndWire` fails before the hub walk, the test now stops on an events-count message that does not print `err`. The dropped `seam.Under` check printed it.

No other case found against the F1, F3, F5, F6, F8, F9 or F11 proposals.

Tool calls, each for code my context did not show:
1. Read the apply gating in `fabriccore/remotewarp.go` and `fabriccli/cleanup.go`.
2. Searched `fabriccore/cleanup.go` and the lower tests for origin-only and dry-run coverage.
3. Read the `RemoteWarpDelete` rule, the engine broad-flow cleanup test and the `apply` uses in `fabricengine/cleanup.go`.
4. Read the body of `sweepRemoteTaskBranches` in `fabriccli/cleanup.go`.

No throwaway repositories created.
