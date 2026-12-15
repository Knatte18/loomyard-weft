## Left: `//lym:only` marker names a key the hub's `gate.gates` lacks

Re-running `lym gate test --gate darn-guards ./cmd/lym` gives the same refusal as the report.
The marker of `TestAgentFiledIssues_NoCreateIssueOutsideSelfreport` in `cmd/lym/agentfiledissues_test.go` reads `//lym:only darn-guards parent-align finalize`.
It names `parent-align`, and the hub's on-disk `gate` config (`lym config gate --print`) holds no such key.
Its `gates` map holds `batch`, `webster-fix`, `webster`, `finalize`, `adopt`, `darn-write`, `code-burler-fix`, `harden-live`, `harden-burler-fix`, `pr-review` and `darn-guards`.

This is not a stale entry in the code.
The shipped `internal/gateslot/template.yaml` lists `parent-align` as a gate key, and the same marker stands in many other `cmd/lym` and `internal/pattern` tests.
The fault is in the hub-wide gate config, which lives in the board's `_bolt` directory and not in this worktree.
No commit was made, and the worktree is clean.

Two ways to clear it, both needing a choice the record and plan do not make:

1. Add `parent-align` to the hub's `gate.gates`, for example with `lym config gate --set` using the template's entry `parent-align: {tiers: [0], scope: all}`.
   This changes no source.
   `card` is probably missing for the same reason, so it may be the next marker to refuse.
2. Drop `parent-align` from every `//lym:only` marker in the repository.
   This edits many test files and departs from the template's key set.

I did not run `lym gate test --gate darn-write`, because the listed failure is not fixable in source.
