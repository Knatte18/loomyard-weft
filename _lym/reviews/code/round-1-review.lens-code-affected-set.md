```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what each change in the diff forces outside the lines it touches.

**Per change: the affected set I found, and whether the diff covers it**

1. **`--tier` now accepts `tierN`** (`tierFlagValue.Set`, `tierNumberRefusal`, the flag help, the long help, `doc.go`).
   - `RefusesRunAgentCall` uses the same parser. Covered: the new row `tier_name_reaching_the_tier` is in `cli_test.go:91`.
   - The refusal test row in `cli_test.go:161` was rewritten to the new text. Covered.
   - No other copy of the old refusal text ("takes a tier number", "pass the number alone") is left in the repository. Covered.
   - `internal/boardengine/outsidesteps.go:27` lists `--tier` only as a flag that takes a value, so it is unaffected.
   - `internal/gateslot/tiers.go:708` builds commands with the bare number, which is still valid.
   - The stencil-like texts in `planparser/verifymodule.go:86`, `loomshed/plancontext.go:195` and `gatecore/marked.go:14` say `--tier &lt;n&gt;`, `--tier 1` or `--tier &lt;its tier&gt;`. All are still valid.
   - `docs/overview.md:1359` says `[--tier N]...`, which is still a valid form. Not wrong.
   - `--upto` stays number-only, as the summary says. `run.go:433` is consistent with that.

2. **The carried line** (`reusedLine` renamed to `carriedLine`, new text, now printed always).
   - No remaining reader of the old "reuses the earlier pass" text, and no reader of `reusedLine`, in code, tests or docs. Covered.
   - `doc.go:571–575` was updated.
   - `scopes_integration_test.go`'s `wantCarried` now asserts `--no-carry`. It reads `g.stdout`, which this file's other assertions use for stderr lines too, so the combined stream is consistent.
   - None of `docs/*.md` describes the carried line. No doc left stale.

3. **Farm-skip tally and its closing line** (`farmSkipTally`, `printClosing`, `runEnd.farmSkips`, `tierResult.farmSkipped`, the new `rerunAfterFarm` parameter).
   - `rerunAfterFarm` has one caller, `farmroute.go:514`, which is updated.
   - `printFailedRuns` has three callers. The two tier-loop closings (`run.go:299` and `run.go:322`) moved to `printClosing`. The lint-only path (`run.go:115`) keeps `printFailedRuns`, which is fine because that path has no farm runs.
   - The test field `wantFarmSkips` is used by `runFallbackCase`. Covered.
   - The package doc `farmdoc.go` was updated.
   - `docs/gate-farm.md:664–686`, the repository's user doc on how farm skips are handled, was **not** updated (finding 1).

4. **Commit messages and departures.** The three behaviour commits carry `Root-Cause:` trailers that name code the diff changes (`reportCarried`, `tierFlagValue.Set`, `runEnd`). There are no `Pattern-Departure:` or `Loosened-Check:` trailers.
   - The old `cli_test.go` row that asserted the `tier3` refusal was replaced, not loosened. The behaviour it pinned was changed on purpose, and the new row pins the new refusal.
   - No PATTERN changes are declared, and none land. Nothing to check.

**Findings**

1. LOW · consistency · `docs/gate-farm.md:664–686`. The user doc on farm-skipped tests is not updated for the new closing line.
   - It describes what the call's output names for farm skips: "named in the call's output" for upkeep at line 666, and "The call's output names every test it moved" at line 682.
   - It does not mention the new closing line, which counts the farm's skips and those that did not run on the hub machine.
   - The diff documents that line only in the package doc, at `internal/gatecli/farmdoc.go:340–341`.
   - Evidence: `docs/gate-farm.md:660–686`, read via grep and sed.

I created no throwaway repositories.

Tool calls:
1. Grep for leftover old refusal and carried-line text, for `--tier` readers outside gatecli, and for docs on farm skips. My context lacked any search beyond gatecli.
2. Grep for `--tier` parsing and use in the candidate packages, for carry text in docs, and a read of the farm-skip section of `docs/gate-farm.md`. My context did not hold those files.
3. Grep for the forms of `--tier` that docs state, and for carried wording in docs. This checked doc consumers of both output changes.
4. Grep for doc links in `pattern/PATTERN-gate-farm.md` and the remaining carried mentions. This checked whether a rule names `docs/gate-farm.md` as a required doc.
