## Fixed

Nothing. No commit was made, and the worktree is clean.

## Left

The failure is `lym gate test --gate darn-guards`. It stops with: the `//lym:only` marker of `TestAgentFiledIssues_NoCreateIssueOutsideSelfreport` in `cmd/lym` names the gate key `parent-align`, which `gate.gates` does not hold.

- The cause is the hub's gate config, not the source.
  `lym config gate --print` lists no `parent-align` key under `gates`.
  The shipped template, `internal/gateslot/template.yaml:45`, declares `parent-align: {tiers: [0], scope: all}`.
- The marker is right.
  `pattern/PATTERN-test-speed.md:173` requires a whole-repository guard of `cmd/lym` to name `darn-guards parent-align finalize`.
  Many other `cmd/lym` guards carry the same marker line.
- There are two ways to clear it, and neither is a source fix:
  1. Add `parent-align: {tiers: [0], scope: all}` to `gate.gates` with `lym config gate --set`.
     That is a hub config change, outside "change source only", so I did not make it.
  2. Drop `parent-align` from every `//lym:only` marker in `cmd/lym`.
     That contradicts `PATTERN-test-speed`, and a PATTERN change is not mine to make.

I did not run `lym gate test --gate darn-write`, because the guard pass cannot get past config validation.
