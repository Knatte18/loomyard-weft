## Left unfixed

The one failure in the report is left, and I changed no file.

The gate refuses the `//lym:only darn-guards parent-align finalize` marker of `TestAgentFiledIssues_NoCreateIssueOutsideSelfreport` in `cmd/lym/agentfiledissues_test.go`.
It names the key `parent-align`, and the hub's `gate.gates` does not hold that key.
`lym config gate --print` lists `batch`, `webster-fix`, `webster`, `finalize`, `adopt`, `darn-write`, `code-burler-fix`, `harden-live`, `harden-burler-fix`, `pr-review` and `darn-guards`.
It has no `parent-align`, and no `card` or `upkeep` either.

The marker is correct as written.
`internal/gateslot/template.yaml` declares `parent-align: {tiers: [0], scope: all}`, and `pattern/PATTERN-test-speed.md` requires the whole-repository guards of `cmd/lym` to name `darn-guards parent-align finalize`.
Many other test files carry the same marker, so editing the markers would break that rule.
The fault is in the hub's gate config, which is hub state kept in the board directory.
It is not repository source, so it is outside what I may change.

Two ways to clear it:

- Add the key to the hub's gate config with `lym config gate --set parent-align="{tiers: [0], scope: all}"`, or add it through `lym config gate` and run `lym config reconcile`.
  This is the fix I recommend, and it needs the operator or the parent.
- Remove `parent-align` from the markers.
  I advise against it, because it contradicts `PATTERN-test-speed`.

The worktree is clean and I made no commits.
