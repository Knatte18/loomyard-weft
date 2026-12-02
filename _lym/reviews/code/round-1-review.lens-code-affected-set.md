```yaml
lens: code-affected-set
outcome: reported
```

The code-affected-set lens covered everything outside the changed lines that reads or describes the changed behaviour. It found two kept findings (one MEDIUM, one LOW) and one unverified risk for the handler.

**Per change, the affected set and whether it is covered:**

1. **The tmux-tier refusal moved from `flagShapeRefusal` to `tmuxTierRefusal` and now runs after config load.**
   - Callers: `run.go:46` (`flagShapeRefusal`) and `run.go:80` (`tmuxTierRefusal`). Covered.
   - `detachfront.go:259` (`cappedCall`) gates capping on `flagShapeRefusal`, so a run agent's no-package tmux-tier call now gets capped. It is refused later in the detached runner's `runTest`. I did not verify that the runner still sees the run agent's strand env (see the unverified item below).
   - Docs: `gatecli/doc.go`, the `gateslot.TmuxTier` doc and `cli_test.go`. Covered.
   - `docs/dotnet-hub.md:179` (`lym gate test --wait --tier 2 -- &lt;benchmark arguments&gt;` in a dotnet hub) is now allowed for a run agent and needs no change.
   - No stencil or pattern file names the refusal (grep of `internal/stencilstore`, `pattern`, `PATTERN.md`). Covered.

2. **A caller's `--filter` replaces the tier's filter (`filterArgument`).**
   - Readers: `renderTierCommand`, `tiers_unix_test.go`, the `cli.go` help text, `gatecli/doc.go`, the `gateslot.Tier.Filter` doc and `docs/dotnet-hub.md`. All updated.
   - `docs/overview.md` says nothing of filter composition. Covered.

3. **A failure keeps up to `failureKeptLines` (80) lines, counts the dropped ones, and the report adds a `... N more lines of this failure; …` line.**
   - The report parsers in `internal/gateslot/runlog.go` (`FailedTests`, `NamedFailedTests`, `ReportedFailures`, `TierRunFailures`, `TierFailureNames`, `PackagesFailedOutsideTests`) still work. The marker line is indented by four spaces, so the unindented `ReportCutPrefix` check never fires on it, and it reads as failure output.
   - `ReportedFailures` → `runplan.ParseVerifyRun` → `capTail` → `VerifyFailure.Tail` → `failuretrace.Locations` and `websterengine/triage.go` are left wrong. See finding 1.
   - `docs/overview.md:1009` still says "first lines". See finding 2.

4. **The memory guard's over-limit reason is longer and its way forward changed.**
   - Consumers: `GuardKill.Line` passes through `farmserve/runner.go:230` and `farmwire.GuardKill` to `gatecli/farmattempt.go:334`. All pass the line through unparsed. Covered.
   - `tierrun_test.go:399` uses an independent fixture line and is not produced by `memoryGuardLine`. Not affected.
   - `docs/overview.md:1037` ("names its package") is still true. Covered.

5. **Commit messages and departures.** All four commits carry a `Root-Cause:` trailer naming the defect the diff removes. There are no `Pattern-Departure:` or `Loosened-Check:` trailers, and the directive declares no PATTERN changes. Covered.

**Findings**

1. **MEDIUM, design — `internal/gatecli/counters.go:102` (`failureKeptLines = failureReportLines`), with its effect at `internal/runplan/verifyparse.go:96`.**
   - Summary: the verify failure tail now loses each failure's opening lines and gains the "log named above" marker.
   - Evidence: `ReportedFailures` (`runlog.go:553-557`) copies every four-space-indented line into `Lines`, now including the hidden-lines marker. `ParseVerifyRun` feeds them to `capTail`, which keeps the *last* `failureTailMaxLines = 40` lines (`verifyparse.go:38`, `261-266`).
   - Before the change a failure held at most eight lines, so `Tail` held the whole failure: the error message, got/want, or `panic:` and its first frames. Now a failure that fits the report can hold up to 80 lines. `Tail` then drops the opening error and first frames and ends with `... N more lines of this failure; the log named above holds them`, which refers to no log in a `VerifyFailure` record.
   - `Tail` is read by `failuretrace.Locations` (`locations.go:42`) for `path:line` locations and by `websterengine/triage.go:73,77` for the output shown to fixers.
   - Fix: make `ReportedFailures` skip the hidden-lines line, or `capTail` keep the first lines. The `ReportedFailure.Lines` doc (`runlog.go:527`, "the failure's own output lines") should then still hold.

2. **LOW, consistency — `docs/overview.md:1009`.**
   - Summary: the overview still says a failure report lists each failure with its "first lines".
   - Evidence: the diff changed the matching sentence in `internal/gatecli/doc.go` from "the first lines it printed" to "the lines it printed". Each failure now shows every kept line while the report fits its bound, plus a counting line.

**Unverified, for the handler:** `detachfront.go:258-260` (`cappedCall`) no longer catches the tmux-tier refusal, so a run agent's call that names no package can now be capped into a detached runner. The refusal then holds only if that runner's `runTest` still sets `request.runAgent`, which comes from the caller's `agentname.StrandNameEnv`. The comment at `detachfront.go:257` ("A call whose flags are malformed is never capped, so the in-process run refuses it") no longer covers this refusal. My tool budget ran out before I could check whether the runner inherits the strand env.

Tool calls:
1. Grep of docs, stencils and code for the changed wording (filter ANDing, the tmux-tier refusal, kill-line text): the manifest held no search outside the diff.
2. Grep for consumers of the failure-report constants and `GuardKill`: the report parsers and farm paths were not in the manifest.
3. Read `internal/gateslot/runlog.go:410-759`: the report parsers that read the new marker line.
4. Grep for `ReportedFailures` and `.Lines` consumers and for docs naming the memory guard and failure report, then read `verifyparse.go`, `docs/overview.md` and `docs/dotnet-hub.md` spans: the downstream reader and docs describing the changed behaviour.
5. Read `docs/overview.md:1030-1045` and `capTail`: the guard description and how the tail is cut.
6. Read `failureTailMaxLines`, `failuretrace` and `triage` uses of `Tail`: the readers of the affected tail.

I created no throwaway repositories.
