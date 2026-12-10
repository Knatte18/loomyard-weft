```yaml
lens: interactions
outcome: reported
```

Task: review the decision record's decision pairs and acceptance criteria under the interactions lens.

**Findings**

1. **MEDIUM, D2 against D4: D4 drops critical cases that D2 says must keep a real-git step.**
   - D2 says a step guarding something critical keeps one real-git step for its effect. It names three such effects: wrong code merged, a landing lost or pushed behind origin, and a restore that loses a file.
   - D4 keeps only one guard step, "a parent lock released during the gate, which moves nothing". Its accepted-loss list then drops cases in D2's own classes:
     - "the leader that died before its landings": landings lost before the prune.
     - The owner changed during the batch gate (`TestFinalizeQueue_BatchRecordsAndGuards`): it moves nothing, the same class as the lock-release step, and is neither kept nor listed as lost.
     - `ActsOnItsOutcome`'s "a parent holding the work is held" and "a landed run whose file the parent rewrote is held": both guard against merging wrong code.
   - Either D2 should read "one real-git step per critical effect kind", or D4 should keep these cases.

2. **MEDIUM, D1 against D4, D6 and their criteria: the 6 s split rule contradicts the fixed counts.**
   - D1 says any flow over 6 s alone splits into parallel flows.
   - D4's decision and its criterion fix "four queue flows". D6's criterion fixes "one broad test per family". Only D5 states the split.
   - The batch flow D4 keeps is the riskiest: chain gate, conflicting member, moved-parent rebuild and lock-release, sequentially over one copy. `TestFinalizeQueue_LandsABatch` alone ran 11.8 s in the study.
   - D11 also assigns the 6 s measurement only to task 3. Tasks 1 and 2 state git-process counts only, so a queue flow over 6 s is found after task 1 has landed, when its fix is outside task 3's scope.
   - The fix is to let D4 and D6 read "four flows, split as D1 requires", and to have each task check the 6 s bound for the flows it writes.

3. **MEDIUM, D10 against D11: tasks 1 and 2 act on the study without updating its preamble.**
   - D11 gives D10 to task 3 only. Task 1 acts on rank 3, and task 2 reworks rank 5's output and carries the rest of rank 3.
   - PATTERN-research-preamble says "A change that acts on a study … updates the report's preamble and its index entry in the same change".
   - Each task's change needs its own preamble and index update. D10's status rule stays as written.

4. **LOW, D3's bound against D4 and D5's cuts: the bound's claim does not hold for every extraction.**
   - D3's bound says the kept flows of D4 to D6 "still run that code over real git" for each extracted function.
   - An extraction made because its step was cut, such as the leader-died prune or the moved-parent give-up, sits on a branch no kept step reaches. Only its tier0 rows exercise it.
   - The bound should say that only the kept steps' branches run over real git.

5. **LOW, D4 internal: one case is both kept and listed as lost.**
   - The accepted-loss list names "the failure-flow cases" as lost.
   - D4's lone-landing flow keeps "a dirtied parent left unmoved", which is a `TestFinalizeQueue_FailureFlow` phase.
   - The loss list should name the specific failure-flow cases it gives up.

6. **LOW, D1's criterion against the load risk in Open risks: no outcome is defined when the targets miss under load.**
   - The criterion requires medians of at most 12 s and 25 s.
   - The Open risks line concedes that with no quiet window the median may miss even when the change meets the target.
   - The record does not say whether a miss under load fails the criterion or is stated with its load.

7. **LOW, D4 against D7: template size against registration count is unbounded.**
   - D4 forbids adding runs, so one template copy must hold every run that all of a flow's sequential steps consume, because a landed run cannot land again.
   - D7 asks for few registrations, each built once per binary.
   - Large templates move git processes into the per-binary build. That is the 3,912 outside any test that D7 aims to cut, and D1's trace count would show the shift only in total.

**Pairs checked**

- D1 with D4 (6 s bound against fixed flow count): broken (finding 2).
- D1 with D5 (split rule): held.
- D1 with D6 (fold against bound): broken (finding 2).
- D1 with D9 (tier2 figure): held.
- D1 with D11 (where the figures are measured): broken in part (finding 2).
- D1 criterion with the load risk: broken in part (finding 6).
- D2 with D4 (critical-guard rule against the loss list): broken (finding 1).
- D2 with D5 (critical "pushed behind origin" steps kept): held.
- D2 with D3 (a decision step goes only when a tier0 row holds it; standing-fake rows count): held.
- D3 with D4 and D5 (the bound's claim about kept flows): broken in part (finding 4).
- D3 with D6 (loomcore stays stdlib-only; already-pure functions tested at tier0 stay in place): held.
- D4 with D7 (no runs added against few templates): held, with tension (finding 7).
- D4 internal (kept dirtied-parent step against "failure-flow cases" lost): broken (finding 5).
- D5 with D7 (adding pairs to the four-pair template): held.
- D6 with D1 (serial tests at most 1 s, env var passed to the process): held.
- D7 with D8 (new registrations and copy sites counted, cap set at the end): held.
- D8 with D11 (cap in task 3, after tasks 1 and 2 add sites): held.
- D10 with D11 (preamble updated only in task 3): broken (finding 3).
- The D2/D4 criterion against D3 (rows "that hold its rule" may be standing-fake rows): held.
- Constraints (landingshed's tier0 coverage, no new stand-in) against D3 and D4: held.

**Further tool calls:** none. My context already held everything this lens needed.
