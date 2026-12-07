```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced what the diff's changed messages, behaviour and doc claims reach outside the lines it touches.

**Per change, the set found, and whether it is covered**

1. **The tool skip now also covers capability skips** (`missingCapabilitySkip`, the `goJSONCounter.observeTest` skip branch). This one widens a meaning that `runEnd.toolSkipped`, `gatecore.PassFacts.ToolSkipped`, the upkeep pass rule and the upkeep stencil all depend on.
   - Covered: `counters.go`, `tierrun.go`, `run.go`, `junitcounter.go`, `internal/gatecli/doc.go:530`, `farmdoc.go`, the `docs/gate-farm.md` paragraph at :271-276, and `counters_test.go`'s row.
   - Not covered: `internal/gatecore/green.go:107`, `docs/gate-farm.md:265-266`, `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md:9` and the `counters_test.go:168` field comment.
2. **The `describeToolSkips` wording changed** to "for a missing program or host capability". Readers are the `toolSkipLine`, `farmRerunCause`, `failOnCarriedToolSkips` and `runSkippedHere` lines, plus the expected strings in `farmroute_test.go` (:243, :294).
   - Tests: covered.
   - Upkeep stencil: not covered, because it matches the old wording (see finding 1).
3. **The `toolSkipLine` local way forward changed.** No test or doc asserts the old "put the program on this machine's PATH" text, so nothing is left stale.
4. **`runFarm` now moves only the skipped tests instead of rerunning the whole tier.** The readers are `farmdoc.go`, the `runFarm` doc, `farmRerunCause`'s doc, the `docs/gate-farm.md` paragraph at :271-279, and the new row in `TestFallbacksOverAScriptedFarm`. All are covered.
5. **New `counterKind.selectTests` field.** The only reader is `skippedTestsRun`, and only go-json sets it. Covered.
6. **New `tierResult.toolSkipsHere` field.** Written by `runSkippedHere`, read by `report`. Covered.
7. **`docs/gate-farm.md` toolchains claim** (uv with the python entry, node and npm with the typescript entry). It matches the `languages.yaml` farm blocks at :154 (`[python3, uv]`) and :202 (`[node, npm]`). Covered.
8. **Commit messages and departures.** The one commit carries a `Root-Cause:` trailer, which the bug-fix answer key needs. There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and the directive declares no PATTERN changes, so there is nothing to check under those headings.

**Findings**

1. **MEDIUM**, class `consistency`. Location: `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md:9`.
   - The diff makes a Landlock or user-bus skip a tool skip, and an upkeep call with no `--host` keeps such a farm pass with its skips named (`farmroute.go`, `runFarm`'s `skipsStand` path).
   - The upkeep step's stencil still only excuses "A line naming tests skipped for a program not on the farm's PATH".
   - The printed line now reads "skipped N tests for a missing program or host capability". So an upkeep agent that meets a `TestArea` capability skip can take it for a failure: it may file a note or rerun with another `--host`, which the stencil forbids for program skips.
   - Fix: widen the stencil line to tests skipped for a program or host capability the farm lacks.
   - Evidence: stencil line 9; `farmroute.go` `describeToolSkips` and `toolSkipLine`; `counters.go` `missingCapabilitySkip`.
2. **LOW**, class `consistency`. Location: `docs/gate-farm.md:265-266`.
   - The upkeep paragraph says only a test that "skips on the farm for a program not on its PATH stays skipped there, named in the call's output". After the diff, a capability skip on an upkeep call also stands, named.
   - The diff's new paragraph at :271 says "On any other call", which implies the upkeep paragraph covers the same set of skips, but it names programs only.
   - Evidence: `docs/gate-farm.md:265-273`; `runFarm`'s `skipsStand` branch.
3. **LOW**, class `consistency`. Location: `internal/gatecore/green.go:107`.
   - The `PassFacts.ToolSkipped` doc still reads "skipped for a program its host lacks". Its writer, `runEnd.toolSkipped` (`run.go:842`, its doc changed at :327), now also sets it for a missing host capability. So a local pass with a capability skip is no longer recorded, a behaviour change the summary itself names, and this comment misstates it.
   - Evidence: `green.go:107-117`; `run.go:327-329` and :842.
4. **NIT**, class `consistency`. Location: `internal/gatecli/counters_test.go:168`.
   - The `wantToolSkips` field comment still says "the tests that skipped for a program not on the PATH", while the changed row now expects capability skips in it too.
   - Evidence: `counters_test.go:168` and :224-240.

I created no throwaway repository.

**Tool calls**
1. grep across the repository's .go, .md, .yaml and .tmpl files for the old skip wording, to find readers outside the diff that my context lacked.
2. grep for the stale wording sites, `ToolSkipped` readers outside `gatecli`, and doc passages on farm skips: to get line numbers and the `gatecore` reader my context lacked.
3. Read the upkeep stencil lines 1-20, `docs/gate-farm.md` 258-272, `gatecore/green.go` 100-118, and grep for Landlock and user-bus docs: to read the affected members' text, which my context lacked.
