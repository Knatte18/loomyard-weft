```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions.** The decision record has only the five `## What to do` points of the board entry under `## Goal`. It has no `Added after Discussion` entries.
- G1: name the host of each tier in the summary line and the failure report.
- G2: give `--host farm` in the findings, or rerun on the same host.
- G3: match farm placement to the tools a test needs, or rerun locally a test that skipped on the farm for a missing tool.
- G4: report missing-tool skips with their reason and a `--host local` hint, and never carry such a pass as green.
- G5: lym's own farm tests pass, or skip with a stated reason, inside a farm run.

**Per change, the decision it traces to:**
- C1: `gateslot.TierSummaryLine` adds `host local` or `host farm:&lt;machine&gt;`, with `runlog_test.go`, `slotwait_test.go` and `gatecli/doc.go` updated. Traces to G1; the test and doc edits are forced by it.
- C2: `failedRun.host`, the failure-report header text, `tierFailedRun`, and their tests and doc lines. Traces to G1 and G2.
- C3: the counter's `ToolSkips` (`missingToolSkip`, `toolSkip`, the go-json skip branch, vstest returning nil), `tierResult.toolSkips`, and the `TestCounters` row. Traces to G3 and G4 as the detection both need.
- C4: `farmRerunCause` with a tool-skip branch, `describeToolSkips`, the `TestFarmRerunCause` row, and the doc lines in `farmroute.go` and `doc.go`. Traces to G3, through its "rerun locally" option.
- C5: `toolSkipLine` printed in `report`, `runEnd.toolSkipped`, and the `runGreenAware` gate on `recordPass`. Traces to G4.
- C6: `farmwire.RunEnv` set by the farm runner, `farmkit.SkipInsideFarmRun`, its use in the three tests, and the `farmserve/doc.go` line. Traces to G5.
- C7: commit `2a50918`, which re-wraps comments in gatecli. Forced by the comment lines that C1–C5 added.

**Per decision, the changes that build it:**
- G1: C1 and C2.
- G2: C2.
- G3: C3 and C4. Only the "rerun locally" option is built; the board accepts either option.
- G4: C3 and C5. Only partly built; see F1.
- G5: C6.

No change traces to no decision.

**Findings**

F1. Severity MEDIUM, class `scope`. Location: `internal/gatecli/counters.go:101` (`missingToolSkip`).
- Summary: G4 ("never carry a pass as green when its tests skipped for a tool the chosen host lacks") is built only for the skip wordings the pattern matches.
- The pattern misses wordings that the repository's own tier-2 and tier-3 tests print:
  - `tmux not found on PATH` in `internal/loomcli/smoke_test.go:72` (tier 2), `internal/orchcli/smoke_cycle_test.go:192` (tier 3) and `internal/webstercli/cli_tmux_test.go:48` (tier 2);
  - `sh not found on PATH` in `internal/webstercli/smoke_test.go:94` (tier 3);
  - `tmux not found in PATH or LYM_REED_TMUX` in `internal/reedcli/smoke_test.go:64`;
  - `no bash found on PATH` in `internal/reedcli/smoke_test.go:217`.
- A tier whose tests skip with one of these wordings is still recorded green and carried, on the farm or locally. G3's local rerun and G4's `--host local` hint are skipped for them too.
- Fix: widen the detection to the repository's real skip wordings, or make those tests use a wording the pattern matches.

No tool calls; I created no throwaway repository.
