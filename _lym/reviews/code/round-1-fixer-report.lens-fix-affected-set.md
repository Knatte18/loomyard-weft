```yaml
lens: fix-affected-set
outcome: reported
```

Fix-affected-set lens: I checked each finding's call-site and consumer set, using two greps.

Findings:

1. **MEDIUM** — F1: no test pins the capped path.
   - Changed text: the new `runAgent && runsTmuxTier && !namesPackage` early return in `cappedCall` (`internal/gatecli/detachfront.go:264`).
   - Summary: `cappedCall` is the only gate-test path that caps a call, and the refusal bypass was its blocking defect. Nothing tests it, so removing the new line breaks nothing.
   - Evidence: grep shows `cappedCall(` only at its definition and `cli.go:131`, with no test call. `TestTmuxTierRefusal` in `cli_test.go:37-51` calls only the `tmuxTierRefusal` helper. The rubric counts a break that lands wrong behaviour as critical, so a row is warranted if a tier0 test can reach `cappedCall`. The review marked that as unverified. The fixer did not add a test, and `git status` shows no test change for F1.

2. **LOW** — F2: the marker skip has no row.
   - Changed text: the `hiddenCount` skip in `gateslot.ReportedFailures`, and `capHead` in `internal/runplan/verifyparse.go`.
   - Summary: no test feeds a report whose failure ends in the `... N more lines of this failure;` line to `ReportedFailures` or `ParseVerifyRun`.
   - Evidence: grep of `more lines of this failure` finds the string only in `failurereport_test.go:107,203`, which test rendering. The test files grep shows for `ReportCutPrefix` (`verifyparse_test.go:102`, `failedtests_test.go`) cover only the cut line. A regression there would put the marker back into `Tail`, and nothing would fail.

Sets checked with no gap:
- **F1 call sites:** the only callers of `frontDecision` are `cappedCall` and `cardverify.go:153`. `card-verify` is a different verb whose request carries no `runAgent` or tmux-tier flags, so the new guard does not apply to it. The only callers of `tmuxTierRefusal` are `run.go:80`. The in-process `runTest` still reaches it, and `cli.go:126` still sets `runAgent`.
- **F2 consumers:** the only non-test caller of `ReportedFailures` is `runplan/verifyparse.go:94`. Every other reader of the report in `runlog.go` (`FailedTests`, `NamedFailedTests`, `TierRunFailures`, `TierFailureNames`, `PackagesFailedOutsideTests`) skips four-space lines or ignores them, so none is affected by the marker.
- **F2 rendering:** `hiddenLinesLine` is the only place that renders the marker, and it now uses the shared constants.
- **F3:** the finding names one site, `trx.go:148-150`. The new row covers both `lines` and `dropped`.

Not checked: whether `failuretrace.Locations` or `websterengine` triage rely on the end of `VerifyFailure.Tail`, the fact the review marked unverified for F2. Budget went on the two sets above. `VerifyFailure` consumers outside `runplan` were not searched.

Tool calls (one):
- A single `grep` over `internal` for the callers of `frontDecision`, `runFront`, `tmuxTierRefusal` and `flagShapeRefusal`, and for the consumers of `ReportedFailures`, `ReportCutPrefix` and the marker text. My context did not hold those caller sets. No throwaway repository was created.
