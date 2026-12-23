```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: I traced each change in the diff to the goal points of the board entry. The answer key is a decision record with no `Added after Discussion` entries.

**Decisions (goal points of the board entry)**

| Id | Goal point | Built by |
|---|---|---|
| G1 | Start with a measurement of which tests start the most processes and git calls, and work from the costliest down | C1, in part (F2) |
| G2 | Build the live farm, the hub and the worktree fixtures once for flows that can share them | Hub: C3, C4. Worktree and repository: C1 (reset), C5, C6. Live farm: none (F1) |
| G3 | Fold narrow tests that repeat a flow | C2 |
| G4 | Leave the production code alone | Holds: only `_test.go` files and two research docs change |
| G5 | Replace no real farm, git or process with a recorded or faked one | Holds: the fallback rows' scripted farm is older than the diff |
| G6 | What stays guarded | C2 names a cover for each removed step in commit 142a3384b. I left the soundness of each cover to the other reviewers |
| G7 | Report test count, processes and git calls before and after | The table in `_lym/landing/summary.md` |

**Changes**

| Id | Change | Traces to |
|---|---|---|
| C1 | `scopesHub.primeChanged` and `editPrime`; `reset` restores the prime only after a change | G2 |
| C2 | Folded or removed steps in `TestGateTest_ScopeFlows` | G3 |
| C3 | One hub per table for the python and typescript red-first rows, with their header comments | G2 |
| C4 | The detached-runner and `BuildWorktree` steps use the flow's hub; `stepStart`, the dropped `hubgeom` import and the flow's doc comment | G2, the rest forced by it |
| C5 | One repository for the inert-carry rows | G2 |
| C6 | `cleanRepo`, shared by the over-budget fallback rows | G2 |
| C7 | `localStarted` channel replaced by `localMarker`, a file the local command makes | None (F3) |
| C8 | Outcome lines in `test-cut-fault-study.md` and `docs/research/README.md` | Forced, by `PATTERN-research-preamble` |

**Findings**

**F1. MEDIUM, class `scope`. No live farm fixture is shared, although the entry names the live farm first.**
- **Location:** `_lym/landing/summary.md`, "Left alone" bullet; `internal/gatecli/farmrun_integration_linux_test.go:1303` and `:1345`.
- **What is missing:** the diff changes no test that starts a real farm. The description says those tests "keep their farms and their cost" and are "the next largest group".
- **Candidates:** `TestFarmLeaseFlowsOnOneLiveFarm` (`:1306`) and `TestFarmWorktreeFlowsOnOneLiveFarm` (`:1348`) each build a rig and start a farm. Both use the same Go fixture hub, and both declare their tiers before the listener starts. The diff does not say why they cannot share one farm.
- **Not candidates on their face:** the python and dotnet farm tests set `ownCaches` and say why, and `TestFarmListenerLifeCycle` restarts its listener.
- **The stated reason:** "other work is changing the same files" is partly true. The `peer-join-and-roles` branch changes `farmpeerlink_integration_linux_test.go` (66 lines), `pair_integration_linux_test.go` (24) and `farmrun_integration_linux_test.go` (3). The record holds no entry or ruling that lets the run skip this part, and three lines in `farmrun` is a small overlap.
- **Fix:** share one farm between those two flows, or state in the description what keeps them apart. If it is left out only because of the parallel work, that is for the run's parent to rule on.

**F2. LOW, class `scope`. The opening measurement is not shown.**
- **Location:** `_lym/landing/summary.md`, "Scope flow" and "Left alone" bullets.
- **Evidence:** the description calls `TestGateTest_ScopeFlows` "the costliest test" and the live farm tests "the next largest group". The only per-test figure in the description or the four commit messages is the scope flow's 577 to 474 git processes. A reader cannot check the order of work G1 asks for.
- **Fix:** add the measured processes and git calls of the costliest tests, if the run still has them. Otherwise drop the two ranking claims.

**F3. LOW, class `scope`. The race fix in the fallback row traces to no goal point.**
- **Location:** `internal/gatecli/farmroute_integration_linux_test.go:92-109` and `:527-531`.
- **Evidence:** the entry asks for cheaper tests with the same guard. This change makes a flaky ordering reliable, and no shared fixture forces it. It has no `Pattern-Departure:` trailer. Commit 1c3520988 and the description both state it openly, and it touches only test code.
- **Fix:** no revert is needed on correctness grounds. The parent can accept it as an extra.

**Tool calls (5)**
1. Grep for farm and hub fixtures across the integration tests, plus the log of `internal/gatecli`: my context lacked the list of tests that start a live farm.
2. Board entries of `peer-join-and-roles` and `peer-carried-farm-runs`, and the branch list: to check the "other work" reason.
3. Diff stat of `peer-join-and-roles` over `internal/gatecli`, with the live farm flows in `farmrun` and `farmpeerlink`: to see the real overlap and which flows already share a farm.
4. `redfirstdotnet_integration_test.go` and the farm listener life cycle test: to check whether their own fixtures have a stated reason. The dotnet rows' separate hubs do.
5. The python and dotnet live farm tests: same question; both need caches of their own.

I created no throwaway repository.
