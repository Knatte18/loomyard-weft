```yaml
lens: fix-code-correctness
outcome: reported
```

Findings for fix-code-correctness (no BLOCKING):

1. **MEDIUM** — `internal/gateslot/runlog.go` (`ReportedFailures`, the four-space branch, with the new `hiddenCount` skip) and `internal/runplan/verifyparse.go` (`capHead`).
   - The F2 fix has no test.
   - The grep found no test for `ReportedFailures`, `HiddenLinesMid` or `capHead` outside `failurereport_test.go`, which only pins the rendered marker text.
   - Nothing fails if the marker comes back into `Lines`, or if `Tail` goes back to keeping the end of the lines.
   - Before the fix, a failure's `Tail` lost its head and ended on the marker, which is a record-corrupting kind of wrong output.
   - A cheap test would pass `ParseVerifyRun` a log with a report whose failure holds more than 40 lines plus a marker line. It would expect `Tail` to be the first 40 lines and to hold no `... N more lines` text.

2. **LOW** — `internal/gatecli/detachfront.go`, the new branch in `cappedCall`.
   - The branch runs before `CwdFrom` and `frontDecision`, so a tier0 test of it needs no seams, only `testRequest{runAgent: true, tiers: []int{2}}`.
   - The F1 guard is untested, and the review's own premise (a capped call losing the refusal) breaks again silently if the branch is removed.
   - The branch itself is correct. A run agent's call of tier 2 naming no package returns `frontCall{}, false`, so it runs in `runTest`, where `runAgent` is true and `tmuxTierRefusal` applies.
   - A call that `tmuxTierRefusal` does not refuse (a dotnet hub, or a tier whose command takes no targets) now also runs uncapped. The review accepted that cost.

3. **LOW** — `internal/gateslot/runlog.go`, the doc comment of `HiddenLinesMid`.
   - Its text is about 123 characters, over the 120-character semantic-line limit. The `awk` length check on the line output 128 bytes.
   - It also leans on `ReportCutPrefix`, though that is only a same-package constant.
   - It should be split into two sentences, or shortened to "HiddenLinesMid follows the count in the line that counts a failure's lines the report does not show."

Checked and correct:
- `ReportedFailures` skips only an indented line that starts with `... ` and contains `HiddenLinesMid`. A marker under a test or package failure is indented four spaces, so it is skipped; unindented cut lines still end the report.
- `hiddenLinesLine` still renders `... 3 more lines of this failure; the log named above holds them`, matching the strings pinned at `failurereport_test.go:107` and `:203`.
- `capHead` on 80 kept lines returns the first 40. A failure shown at eight lines is returned whole.
- The new TRX test: 83 non-empty lines give 80 kept and 3 dropped. The fixer showed it fails with `dropped` forced to 0, and a wrong kept count would fail the line comparison.

Tool calls:
1. Ran `grep` for tests of `ReportedFailures`, `HiddenLinesMid`, the marker text and `cappedCall`, plus an `awk` length check on the `HiddenLinesMid` comment. My context lacked the test files other than `trx_test.go` and the comment's exact length.
