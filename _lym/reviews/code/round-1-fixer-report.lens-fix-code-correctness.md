```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (`decideRow`, `settleRow`, `launchConfigDir`, `resumeConfigDir`) and whether the added tests fail with the defect in place.

No findings.

- **`decideRow` and `settleRow`:** `decideRow` has the same branch logic the old closure had. A held usable row is kept for `rowKeep`, checked for a task worktree at launch, and resolved from the setting otherwise. The new `held == settled` early return only skips a write that would store an identical row. A held row that is not usable can never equal a settled one, so it is still rewritten.
- **`launchConfigDir`:**
  - A refused decision falls back to `rowConfigDir`, and a task with no row resolves its setting without writing.
  - `pickRow` reaches only `readUsage` and `loggedIn`, both read-only, so the "writes nothing" claim holds.
  - `resumeConfigDir` still returns early when `c.dirs.Board` is empty, so the new `LoadConfig` call never runs for an engine told no hub.
  - `CarryTranscript` and `CheckResume` both go through `resumeConfigDir`, so they agree with each other and with the launch.
  - `resolvedConfigDir` still reads the row as it stands, which is right for a transcript read of a session that is already running.
- **Added tests:** the fixer's red-check run shows each of them failing with its code broken, including the prime carry row, which the fork also traced to the `rowConfigDir` regression. The task rows of `TestClaude_CarryTranscript` do not discriminate, because a row of `{2,2}` gives the same directory under either path. That is acceptable, since F5 only asked for the seeding to move to `SetAccount`.

Minor behaviour change (not a finding): `CheckResume` and `CarryTranscript` now also return an error when `claude.yaml` fails to load, where they used to read only the account file. The launch loads the same config and refuses first, so no new failure appears in practice. The pick can still differ between the carry and the launch if usage records change in between, which the review already marked as unverified.

Further tool calls: none, since the context already held every file and the red-check output.
