```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning each set-premised finding's search to see that the fix covers every member.

**Findings left unchecked:** none of the set-premised ones (F2, F3, F7). F4 has no set to search. F1, F5 and F6 are `decision` findings that the fixer didn't change.

**Findings:** no findings.

- **F2 (`GOTMPDIR` sites):** the only farm-run override site is `internal/farmserve/runner.go:147`. `TestRunnerMode` sends the variable and asserts it is absent, and `doc.go` and `golang.go` agree with the code. `tools/machinecost/newbinary.go:96` sets its own for a local build, and the `docs/research` hits are research records.
- **F3 (the stale 160 MB / 16-CPU figure):** no tracked file still quotes it for these caps. The only "16 CPU" hits are unrelated CPU-minute figures in a speed report.
- **F7 (dropped `StartTime` result before a kill):** the cancel branch at `internal/gaterun/child.go:82` is the one site the finding keys on. The other `startTime, _` hits are outside that cancel path.

Outside my lens: in `internal/farmserve/doc.go`, the new "It removes GOTMPDIR too" follows a sentence about "A command that sees one", so "It" no longer clearly means the override set.

Tool calls:
1. `git grep` for the memory figure across tracked files: my context showed only the two edited comments, not the whole tree.
2. `git grep` for `GOTMPDIR` and the session-bus override mentions: the earlier search covered only `internal/farmserve` and `internal/gaterun`.
3. `git grep` for `KillTree` calls and discarded `StartTime` results: my context had no repo-wide list of these callers.
