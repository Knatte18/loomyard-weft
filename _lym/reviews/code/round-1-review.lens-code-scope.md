```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the board entry's goal points, and every goal point to the diff (code-scope lens).

**Changes to decisions**

The decision record is the only answer key. It has no `Added after Discussion` entries, so the decisions are the goal points.

| Change | Traces to |
|---|---|
| `farmbeside.go`: `besideRun`, `announcedTree`, `besideFarm`, `runExpectedSkips`; the `runFarm` wiring that starts, cancels and stops it | Start the expected tests beside the farm attempt, in local slots |
| `farm_skips` on the run record, `farmSkipsOf`, `listsFarmSkips`, `expectedFarmSkips` | Take the expected list from the same farm's last passing run |
| `runsPackage`, `targetHoldsDir` | Forced: an expected test must still belong to the run |
| `goTestSelection`, `isSubtestOf`, whole paths in `skippedTestsRun` | Select the skipped subtest alone; a kind without `selectTests` keeps the whole-tier rerun |
| `settleFarmSkips`, `missedSkips`, `runSkippedHere` | Every skipped test runs here before a pass |
| `withLocalRun`, the filter on local tool skips | A failure on either machine fails the call |
| `testOutcome`, `Outcomes()`, `countTest`, `countLocalOutcomes` | No test is counted twice |
| `beside.cancel` and `beside.stop`; release deferred ahead of the stop | A failed attempt ends the local part; a full pool never delays the farm |
| `releaseForLocal` waiting for the local run | Forced: a timed re-run would otherwise share the machine with it |
| `SkippedRerun.Start`, `skipped_rerun_start` in the report | Check: show that the local part starts before the farm part ends |
| `SkippedRerun.End` | None (finding 2) |
| `failOnSkips`, a wrapper around two unchanged functions | Forced by the added code in `runFarm`; behavior kept |
| Skip functions moved from `farmroute.go` to `farmskips.go`; `SkippedRerun` moved to `gateslot/farmskips.go` | Forced: most of the moved code changes, and `farmroute.go` nears the 1000-line limit. The unchanged functions keep their text |
| Test rows, `report_test.go`, `gate-farm.md`, `doc.go`, `farmdoc.go`, report help | Forced by the changes above |
| `//lym:only darn-write` on `TestTypingLag`, its doc comment, `report.md` | The typing measurement |

**Decisions to changes**

| Goal point | Built by |
|---|---|
| Start expected tests beside the attempt, from the last passing run | Built |
| Select the subtest alone, whole selection otherwise | Built |
| The five result rules | Built |
| `failOnCarriedToolSkips`, `failOnUnmovedToolSkips` and the peer rerun unchanged | Kept |
| `TestTypingLag` out of `finalize` and every whole-tree gate, with doc and report | Built. `finalize` and `adopt` are the whole-tree keys with tier 2, and the marker names neither. `darn-write` lists tiers 0, 1 and 5, so it never runs this tier 2 test, and "only by hand" is true |
| Check: evidence from gate records, before and after | Not built (finding 1) |
| No limit in seconds in a test | Kept |

**Findings**

1. MEDIUM, class `scope`, `_lym/landing/summary.md`, "Check by hand". The goal's Check asks for gate records of a call placed on the farm. They should show the local part starting before the farm part ends, and the tests and binaries started before and after.
   - The description gives only the before figure (154 tests in 6 binaries). It says the effect "is not measured, since that needs this version installed", and neither commit message gives a figure.
   - A scripted-farm test asserts the overlap, but that is not a record of a real farm call.
   - The description discloses the gap, so what remains is getting the measurement or having the parent accept its absence.
   - Evidence: `_lym/discussion/decision-record.md`, `## Check`; `_lym/landing/summary.md`, `## Check by hand`; `internal/gatecli/farmroute_integration_linux_test.go:681`.

2. NIT, class `scope`, `internal/gateslot/farmskips.go`, `SkippedRerun.End`. The diff adds an `end` field to the persisted record that no goal point asks for and no code reads. The report uses `Start` alone, and the Check needs only the local start against the farm part's end. Either drop `End` with its doc lines, or report it.
   - Evidence: `internal/gatecli/farmskips.go:222` is the only writer; `internal/gatecli/report.go:451` reads `Start` only; a search of `internal` and `cmd` found no reader of `End`.

No other change is unrequested, and no other goal point is unbuilt.

**Tool calls**
- `lym config gate --resolved`: which tiers and scopes each gate key has, and whether the hub has a shared build. My context held only the pattern's table, without the tier lists.
- One search and read: the marker of the sibling study test, the readers of `SkippedRerun`, and other mentions of `TestTypingLag`. My context held no search for `End` readers or outside mentions.

I created no throwaway repository.
