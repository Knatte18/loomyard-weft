```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing every change in the diff to the goal points of the board entry. The record has no `Added after Discussion` entries.

**Goal points**
- G1: D10 whole.
- G2: D4, the runner's reads of the stop mark.
- G3: D5, the settling rows on a stop mark.
- G4: D5, `replaces_lym` whole.
- G5: D8 whole, with held entries deferred to action-landing-holds.
- G6: the wait reason of hibernate and of a hub pause.
- G7: the exports.

**Changes and the decision each traces to**

| Change | Traces to |
|---|---|
| `actionengine/stop.go`, `actioncli/stop.go`, `jobName`, `hubPrime`, `stopCommand` and the group help | G1, G7 |
| `RunRecord.StoppedBy`, `stoppedFailure` | G1, G2 |
| `heedStop` before the script, and the mark read under the record lock in `Execute` | G2 |
| `heedStop` as the first step, before any lock. D4 does not name this read, but it lets a stop of an unclaimed run take effect without queueing for the locks. | G1 |
| `judge` and `runFacts`, the stop-mark rows | G3 |
| `RunRecord.Ended`, `reexecBound`, `awaitsReexec`, `Keeper.Settings`/`RunsInstalled`/`CanReexec`, the `reexecFailed` parameter | G4 |
| `selfexec.RunsInstalled` and `CanReexec` | G4 (forced) |
| `actionconfig` key, template, doc and test | G4, G7 |
| `actionengine/report.go`, `dobbyengine/actionreports.go`, `State.ActionsTold`, `ActionDeps.Reports`/`PostFailed`, `beamcli` wiring | G5 |
| `boardengine.WaitedOnBy`, `stillWaitsOn` | G5 (forced: the board's reading exported) |
| `KindActionFailed`, `OperatorRelease`, `closingStencilOf`, `putsStepToOperator`, three new stencils, the notice stencil | G5, G7 |
| `KindActionStart`, `KindActionSettle`, importance; `Step`/`ActionStep`; the script name in the start line | G5, G7 |
| `actionNewsAge`, the one-hour cut-off on reports | **none** (finding 1) |
| `RunRecord.HoldsLandLock`, `LandLockHolder`, `hibernatecli/deps.go`, `hibernateengine` changes | G6 |
| `docs/overview.md`, `PATTERN-action-scripts.md`, package docs, `sandbox_coverage_test.go`, all test changes | forced by the above |

**Goal points and what builds them**
- G1 to G4, G6 and G7: all built by the changes above. No part is missing.
- G5: built, except where finding 1 withholds a report.
- The commits carry no `Pattern-Departure:` trailer, and none is needed for the traced changes.

**Findings**

1. **MEDIUM, class `scope`**: `internal/dobbyengine/actionreports.go`, `actionNewsAge` and its use in `tellAction`.
   - **Summary:** the diff adds a rule that an action settled more than an hour before the dobby first reports it is marked as told, to the orch and to the operator, with nothing sent. No goal point asks for this. D8 says "every line goes to the prime's orch through the run relay, at every level", and names no age limit.
   - **Case:** the dobby settles an action as failed, or `StartNextAction` fails it because its script is gone. The dobby or the machine then stops before the next report step records a memory of it, and starts again over an hour later. `told.Key` differs from the report's key and `old` is true, so both the orch line and the `operator_release` knock-off are dropped for good, without a log line. The entries waiting on the action then wait in silence, which D8's rationale is written to prevent.
   - **Second case:** a prime taken over by another machine drops a failure the first machine never managed to post.
   - **Limit:** a post that fails while the dobby runs is not affected, because the key is recorded on the first attempt.
   - **Fix:** remove the cut-off for `failed` reports at least, or have the parent rule on it. The change description states it as the writer's own design decision.
   - **Evidence:** `internal/dobbyengine/actionreports.go:21-23` (constant) and `tellAction` (`old := … > actionNewsAge`). The test row `AnActionSettledLongAgoIsNoNews` in `actionreports_test.go` pins the drop for a failed `operator_release` action. `_lym/discussion/decision-record.md:124` holds the D8 text.

No other change lacks a decision, and no decision lacks a change.

**Tool calls**
1. `git grep`, `git ls-files` and `lym gate baseline --help`: where the test-count baseline is kept. The change description says it was raised, and my context did not show whether that belongs in the diff. It lives in the hub's gate directory, so its absence from the diff is no gap.
2. `git log`, `git diff --stat` and `git grep` over `PATTERN.md`, the orch stencils and `docs/overview.md`: whether another tracked text describes actions and needed a change. My context held only the diffed parts.

I created no throwaway repository.
