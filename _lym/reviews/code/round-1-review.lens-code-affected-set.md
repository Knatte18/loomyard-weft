```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced each output, signature and behaviour the diff changes to everything that reads, asserts or documents it.

**Per change, the set I found:**

- **`gateslot.TierSummaryLine` now adds `host local` or `host farm:&lt;machine&gt;`.**
  - Covered: `tierSummaryPattern` (`internal/gateslot/runlog.go:74`, `tier(\d+) .* discovered`) is what `FailedTier` and `TierDiscovered` use, and its `.*` absorbs the new text.
  - Covered: `TestTierSummaryLine` and `TestSummaryLineShowsTheSlotWaitAlone` are updated, and `internal/gatecli/doc.go:629` documents the line.
  - No doc, stencil or spec outside `docs/research` and `docs/benchmarks` quotes the line's form. Those two directories hold measurement reports, which are exempt.
  - Left stale: one fixture in `internal/gateslot/startedlines_test.go:36` still has the old form (finding 2).
- **The failure-report header names the farm machine and `--host farm`.**
  - Covered: `reportRunTier` and `TierRunFailures` (`internal/gateslot/runlog.go:886`, `:952`) cut at the first ` (` and the first `)`, which both come before the added text.
  - Covered: the closing failed-runs line does not change, so the `loomshed` `FailedRunsPrefix` readers (`verifygate.go:369`, `verifybudget.go:104`) are unaffected.
  - Covered: the header fixtures in `websterengine/verifyparse_test.go`, `loomshed/verifygate*_test.go` and `landingshed/*_test.go` are all local-run headers, which the diff leaves as they were.
  - Covered: `gatecli/doc.go` documents the farm header.
- **`counter.ToolSkips` added to the interface.**
  - Covered: the only implementors are `goJSONCounter` and `vstestCounter` (`counters.go:401`, `:686`), and the diff updates both. No fake counter exists in the tests.
- **`tierResult.toolSkips` and `runEnd.toolSkipped`.**
  - Covered: `finishTierRun` fills it; `report` reads it; `farmRerunCause` and `runGreenAware` consume it.
  - Covered: `gatecli/doc.go` documents the rerun and the green-record exclusion.
- **Missing-program skip reruns the tier on this machine.**
  - Partly covered: `gatecli/doc.go:548` is updated.
  - Not covered: the farm user doc `docs/gate-farm.md:160` still names only the no-verdict rerun (finding 1). It already omitted the shortage and crash reruns before this diff.
- **`farmwire.RunEnv` (`LYM_FARM_RUN`) in the farm run's final environment.**
  - Covered: it is one named constant in `farmwire`, per `PATTERN-code-conventions`, and `farmserve/doc.go` lists it among the final override set.
  - Covered: `PATTERN-gate-farm` allows run settings to travel beside the tree.
  - No PATTERN or background file lists the run's environment variables, so no rule document is left stale.
- **`farmkit.SkipInsideFarmRun`.**
  - Covered: it sits in a testkit package, per `PATTERN-test-isolation` and `PATTERN-test-only-code`, and `farmkit` already imported `os` and `farmwire`.
  - Covered: its three callers are the tests the commit names.
- **Commit messages and rubric checks.**
  - The `Root-Cause:` trailer on `7fe94d1` names the counter defect and the unrendered host, which the diff changes.
  - No `Pattern-Departure:` or `Loosened-Check:` trailer is needed: the test expectations the diff changes only tighten.
  - Nothing to check for declared PATTERN changes or stencil wording: no changes are declared, and no stencil is touched.

**Findings:**

1. **LOW**, class `consistency`, `docs/gate-farm.md:160`. The farm user doc does not mention three things this diff adds:
   - a farm attempt in which a test skipped for a program not on the farm's PATH is rerun on the caller's machine;
   - the summary line and failure report now name the farm machine;
   - `--host local` is the way forward.

   Evidence: `docs/gate-farm.md:139` and `:160` against the doc changes at `internal/gatecli/doc.go:548-553`. No PATTERN entry names this doc, so this is LOW, not a rule violation.
2. **NIT**, class `consistency`, `internal/gateslot/startedlines_test.go:36`. The `OtherLinesAreSkipped` row still feeds a summary line in the pre-change form (`gate test: tier0 diff wait 0.0s ...`), which the gate no longer prints. The row passes, but it no longer models the real line that `ParseStartedLines` has to skip.

No throwaway repositories created.

Tool calls:
1. A grep for old-form summary lines in tests and docs, the counter implementors, and the header fixtures. My context held only the diff's own tests and the gateslot parsers.
2. Reads of `startedlines_test.go`, the header readers outside gateslot, the host and rerun lines of `docs/gate-farm.md`, and the env and farm lines of the PATTERN backgrounds. None of these were in my context.
3. Reads of the rerun section of `docs/gate-farm.md` and of the env rules in `hermeticenv_test.go`, to see whether the new environment variable or the rerun is documented or governed.
4. A grep for which rule documents name `docs/gate-farm.md`, to set the severity of finding 1.
