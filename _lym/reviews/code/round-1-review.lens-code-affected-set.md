```yaml
lens: code-affected-set
outcome: reported
```

The diff's affected set is almost fully covered. I found two LOW consistency findings: a gate-added `-skip` empties `slowest_tests` although its docs promise that only the caller's words do, and the help's `slowest_tests` line leaves out the partly-carried exclusion.

**Per change: the affected set, covered or not**

1. `gateslot.RunRecord.SlowestTests` and the new `gateslot.PackageTests` type (`runlog.go:167`, `budgetrecord.go:46`)
   - `report.go` runReport is the only reader: covered.
   - The `budgetrecord.go` file header is updated: covered.
   - `runlog_test.go:43` and `watchdogline_test.go:141` use a different `SlowestTests` field on budget findings, which the diff does not change: not affected.
   - PATTERN-tolerant-records: the new key is `omitempty`, so an older binary reading the record ignores it: covered.
   - Field doc `runlog.go:34` says it is empty for a run whose words after `--` filter the tests or change their cost. It is also empty when the gate itself adds a `-skip` (finding 1): not covered.
2. `wholeSlowestTests` and its call in `finishTierRun` (`budget.go:202`, `tierrun.go:514`)
   - `finishTierRun` has two callers, the local attempt (`tierrun.go:288`) and the farm attempt (`farmattempt.go:741`), so both write the field: covered.
   - `countersdoc.go:71-72` describes it, but in terms of the caller's words only (finding 1): not covered.
   - `budget_integration_test.go` asserts the record's packages and tests: covered.
   - The `finishTierRun` doc line is added: covered.
3. Report output keys `tier_runs` and `slowest_tests` (`report.go`)
   - `doc.go` Report section (895–901), the `runReport` doc, the file header and `report_test.go` rows: covered.
   - `docs/overview.md:342` gives a non-exhaustive summary of the verb that already leaves out `calls` and `droppable_exemptions`; nothing in it is now false: not stale.
   - `pattern/PATTERN-test-speed.md:332-384` covers only `package_costs` and exemptions: not affected.
   - No other doc or stencil reads the new keys (grep): covered.
   - `cpu_seconds` is described as user plus system time, which matches `testcost.Cost.CPUSeconds` (`testcost.go:107-108`): covered.
4. Long help shortened to the cap (`report.go:126-150`)
   - The cap is `maxLongBytes = 2000`, tested at `cmd/lym/clitree_test.go:169`, whose message says to "move the long page into the package doc".
   - Every statement dropped from the help is in `doc.go`:
     - unkeyed records group under tier list and scope form (884)
     - `--slug` and `--since` (885)
     - `fixer_findings` (886)
     - `partly_carried` and `farm_first_runs` (893–894)
     - `build_runs` and `build_seconds` (401)
     - `abandoned_*` (895)
     - `skipped_rerun` by call (900)
     - `raised_by` (909)
     - the archive tags (916–919)
   - Covered. One help line is imprecise (finding 2).
5. Research doc preamble and index entry (`bench-tier-times-neve-septim.md`, `README.md:604`)
   - PATTERN-research-preamble: preamble and index entry change together, the status stays `open`, and the index outcome opens with `open`: covered.
   - Tooling-names rule: the index already names landings by slug, for example `lang-rust-row` at `README.md:613`, so `gate-report-slowest-tests` follows that convention: covered.
6. Commit messages and trailers
   - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer appears in the range. None is needed: this is a feature, and no existing assertion is widened.
   - No PATTERN changes are declared in the directive, so none needs to land: covered.

**Findings**

1. **LOW**, class consistency.
   - Location: `internal/gatecli/countersdoc.go:72`, `internal/gateslot/runlog.go:34` and `internal/gatecli/budget.go:204`.
   - Summary: the docs say only the caller's words after `--` empty `slowest_tests`. But `wholeSlowestTests` reads `run.args`, and the gate itself appends a `-skip` there for watched or `//lym:only`-held tests.
   - Effect: a scope-`all` run with held tests keeps no slowest tests, and the docs don't say so.
   - Evidence: `tiers.go` (~226–228) sets `run.args = append(slices.Clone(request.args), watchSkipArgs(names)...)`. `isFilterFlag` treats `skip` as a filter (`emptytier.go` `filterFlags`). `tierrun.go:514` passes `run.args`, unlike `emptyTierFailure`, which reads `request.args` on purpose (`emptytier.go` doc: "The run's args are not read…").
2. **LOW**, class consistency.
   - Location: `internal/gatecli/report.go:143`, the Long help.
   - Summary: the help says `slowest_tests` comes from "the newest run of scope all that measured each package". The code also drops scope-`all` runs that reuse an earlier pass, which the help leaves out; `doc.go:901` and the `runReport` doc state that exclusion.
   - Evidence: `report.go:320`, `if record.ScopeForm == scopeAll &amp;&amp; !record.GuardStep &amp;&amp; len(record.ReusedFrom) == 0`.

**Tool calls**

1. Grep for readers of `slowest_tests` / `SlowestTests` / `tier_runs` and for docs naming `gate report`, which the manifest did not list.
2. Grep for those keys in the gateslot tests, plus `docs/gate-farm.md`, `overview.md`, `dotnet-hub.md` and the stencils, to check for stale descriptions.
3. Grep `PATTERN-test-speed`'s report lines and `doc.go` 870–915, to compare the dropped help text against the package doc.
4. Grep `doc.go` for `build_runs` and the archive tags, and find the Long byte-cap test.
5. Grep the research index's slug-naming precedent and the `testcost.Cost.CPUSeconds` definition.

No throwaway repositories were created.
