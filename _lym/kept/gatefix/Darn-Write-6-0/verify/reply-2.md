## Fixed

Nothing. I made no commit, and the worktree is clean.

## Left

The failure is `gate test: the //lym:only marker of TestAgentFiledIssues_NoCreateIssueOutsideSelfreport in cmd/lym names the gate key "parent-align", which gate.gates does not hold`.

The code is correct, and the fault is in the hub's gate configuration.

- The marker at `cmd/lym/agentfiledissues_test.go:31` reads `//lym:only darn-guards parent-align finalize`.
  `pattern/PATTERN-test-speed.md` ("Slow checks carry `//lym:only`") requires exactly that key list for a whole-repository guard of `cmd/lym`.
- `lym config gate --print` shows the hub's `gates:` map holds `finalize` and `darn-guards`, but not `parent-align`.
  The shipped template, `internal/gateslot/template.yaml`, declares `parent-align: {tiers: [0], scope: all}`.
- The hub's gate config is a hub-wide module committed outside the repository, so it is not source I may change.

I left it because both ways to clear it need a choice outside a fixer's remit:

1. Add `parent-align` to the hub's `gates`, for example `parent-align: {tiers: [0, 1], scope: all}`.
   The way to do it is `lym config gate --set` or an edit at the hub's board dir. This keeps the marker and the pattern as they are, and it is the way I recommend.
2. Remove `parent-align` from this marker, and from the other markers that name it, such as `internal/pattern/overview_test.go:15`.
   That contradicts the PATTERN entry, so it would need a PATTERN change.

Other markers also name `parent-align`, so the gate may report them once the first is cleared.
