```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, checking what the diff's changes force outside the lines it touches.

**List: per change, the affected set**

1. **`NewVerifyGate` and `NewRedFirstGate` signatures (`farmWait`)**
   - Callers: `entries_gate.go:307`, `entries_gate.go:367`, `entries_gatefixer.go:188` and every test call. Covered.
   - The cluster, sampler, arras and hardener rows get the wait through the same `verify` entry. This is covered by the "verify gate of a loom row" text in `docs/gate-farm.md`.
2. **`Site.FarmWait`, `Result.FarmWaited` and the `Verify` loop**
   - Other callers are `landingshed`, `weaverengine/strand.go`, `weaverengine/verify.go` and `runFailedTestsAlone`. They pass nil, so their behaviour is unchanged. Covered.
   - The guard in `verifiedtree_test.go` (a site names `verifytree.Verify` and `Hold`) still holds.
   - `PATTERN-gate-slot` "Verified tree" stays true, since `Verify` still takes no slot and applies no timeout to its command.
   - `PATTERN-daemon-wakeups`: `farmwait.go` is listed in `unboundedWaitFiles`. Covered.
3. **`UnjudgedStop` wording**
   - Readers: `verifyFailureFindings`, `redFirstFailure`, `landingshed`, `weaverengine`. The new branch needs `FarmWaited > 0`, so only the waiting sites change. Covered.
4. **New marker state `farm`**
   - `reviewstatus.go` and its test: covered.
   - `loom-status-spec.md`: not covered (finding 1).
   - `agentActivityFor` and `readAgentActivity`: behaviour is right, because only `paused` is excluded. Their docs and tests are not covered (finding 2).
   - `VerifyRunning`: behaviour is right, because it returns only for `running`. Its doc is not covered (finding 2).
   - `finalizeKeepsLock` and `landingInFlight`: any live marker counts, so they are unchanged.
   - The dobby's verify stall counts from `Started` of a `running` marker, so each rerun starts it afresh. Correct.
5. **`GateResult.Waited` and `run.deadline`**
   - `evaluateGate`, both `rowgate.go` compositions, `shuttleengine/doc.go` and `watchDeadline` (which warns again when the deadline moves out): covered.
   - `batchGateClosure` never waits, so it reports 0. Correct.
   - `budgetClock`: not covered (finding 3).
6. **Uncapped budget finding lines**
   - `BudgetFindingLines`, `WithoutBudgetLines`, `failureLines` and `runlog.go:623` all match by prefix. Covered.
   - Whole lines now deduplicate against the report's indented copy.
7. **`gateFailedReason` cut at `Full log:`**
   - Consumers: `multillm.go:216`, `multillm.go:332`, `burlerfix.go:527`. Covered.
   - Terminal reasons with no such line, such as the drift gate's, pass through unchanged.
8. **`Darn-Write`'s single way forward**
   - `discussionwrite_test.go:89` and `darnwrite_test.go` are covered.
   - The drift gate's reason uses the same lower-case `way forward: `, so it is matched.
9. **Recipe comments** ("a run no test judged, halts the run at this row" in the darn, sampler and arras recipes): still true once the wait is spent.
10. **Stencils and declared PATTERN changes:** the diff touches no stencil, and the directive declares no PATTERN change.
11. **Commit messages:** both commits carry a `Root-Cause:` trailer that names a defect the diff removes. No departure or loosened-check trailer is needed. The renamed crash test keeps both of its old rows.

**Findings**

1. **LOW, consistency, `contracts/specs/loom-status-spec.md:185`**
   - Summary: the spec of the status `waiting` value lists a verify as "running or waiting for a gate slot" and gives one rendering for each. The diff adds `<producer>: verify waiting for the farm <elapsed> (<site>)`, and the spec does not mention it.
   - Evidence: `contracts/specs/loom-status-spec.md:185` and `:198`; `internal/loomcli/reviewstatus.go:141-144`.
   - Fix: add the farm rendering and say that its elapsed counts from the pause's start. The older pause-held note is missing there too, from before this diff.

2. **LOW, consistency, `internal/battencli/dobbynotice.go:268`**
   - Summary: docs that list the marker states leave out the new one.
     - `VerifyRunning` says only a marker that "waits for a gate slot or is held by a pause" reads as none running. A farm marker does too.
     - `agentActivityFor` lists "a running verify" as activity. A verify paused for the farm also reads as activity, and that is what keeps the step from being killed as idle during the wait.
     - `readAgentActivity` describes `workLive` as "the running verify", and it is also true in the farm state.
     - The state tables of the two activity tests have rows for `running` and `paused` only.
   - Evidence: `internal/battencli/dobbynotice.go:268` and `:276`; `internal/loomcli/looparm.go:225-230` and `:240`; `internal/battencli/wire.go:574` and `:605`; `internal/loomcli/reviewstatus_test.go:538-540`; `internal/battencli/wire_seams_test.go:380-381`.
   - Fix: name the farm state in the three docs, and add a `MarkerStateFarm` row to each existing table.

3. **LOW, design, `internal/loomshed/verifygate.go:229`**
   - Summary: the verify budget clock counts the farm pauses, although the run deadline leaves them out.
     - `clock.arm()` stays armed around the whole `Verify` call, so an outage that outlasts the budget (30 minutes by default) fires the notice.
     - The notice says the gate "has run past its 30m0s budget" and "no verify run has failed yet". It does not mention the farm.
     - The clock starts at the first arrival and is never moved by `FarmWaited`, so a later arrival after a long wait also reads as over budget.
   - Evidence: `internal/loomshed/verifygate.go:228-232`; `internal/loomshed/verifybudget.go` (`arm`, `noticeIfSpent`, `verifyBudgetNotice`); `internal/darnengine/template.yaml:5`.
   - Fix: leave the farm pauses out of the budget, or have the notice name the farm wait.

**Tool calls (5 of 6)**
- `loom-status-spec.md` lines 185-215, a search for docs naming the marker, and `runstall.go`: the context held one grep line of the spec and no code of the stall reader.
- A search of docs, recipes and templates for the timeout and budget keys and the "unjudged" wording: the manifest had not searched for these.
- A search for text and tests that assert the reason wording and the report's line cap: the context lacked matches in `sheddriver`, `shedengine` and `shedrecipe`.
- The package docs of `verifytree` and `shuttleengine`, and `verifiedtree_test.go`: the context held only their diff hunks.
- `unchangeableFindings` in `driftengine` and `parentmerge.go`: these are other terminal reasons `Darn-Write` can carry, and the context held no text of them.

No throwaway repository was created.
