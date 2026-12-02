```yaml
lens: fix-consistency
outcome: reported
```

Lens fix-consistency: no findings.

I checked each changed place against its siblings:
- **F2 marker:** `hiddenLinesLine` and `ReportedFailures` now both build and match the marker from `ReportCutPrefix` plus `HiddenLinesMid`. The two failurereport tests that hard-code the marker text still match the rendered form, which is unchanged.
- **F2 docs:** `ReportedFailures` has one consumer outside `gateslot`, `ParseVerifyRun`, and it now uses `capHead`. The `ReportedFailure.Lines` doc ("the failure's own output") and the `VerifyFailure.Tail` doc ("the lines the report holds, which are the first ones") both agree with the change.
- **F1:** The `cappedCall` doc comment now names the tmux-tier case. Its only caller, `cli.go:131`, falls through to `runTest`, where `tmuxTierRefusal` runs with `runAgent` set.
- **F4:** The door line, the design-decisions bullet and the changes list agree.

One side effect, not a finding: in a dotnet hub, a run agent's tmux-tier call that names no package now runs uncapped. The review's `fix` named this cost, and the `cappedCall` comment states the rule.

Calls made (1 of 6):
- One grep for `ReportedFailures`, `ReportedFailure` and "more lines of this failure" across `.go` and `.md` files, because my context lacked the other consumers of the marker and any test or doc that hard-codes its text.

Throwaway repositories created: none.
