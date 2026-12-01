```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked every pair of decisions in the record that act on the same state, and each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D1 × D7, the broad tests as the before-and-after harness: **broken**. Finding 1.
- D1 × D2/D4, pull's cap of 8 git processes: holds at the edge. `RemoteFetchRefspecs` is in-process, so one fetch costs one spawn. Finding 6.
- D1 × D4, net growth of `gitrepo` counted in the line target: held.
- D2 × D8, keeping a value for the whole run versus the verb's locks and the origin judge: **broken**. Finding 2.
- D2 × D3, a runner's result reaching the rule only through `Reread` or the outcome: **broken**. Finding 3.
- D2 × D9, exported reads outside `runRule` (the run-listing reads): held, given D9.
- D3 × D8 and the constraints, merged action kinds versus the mutation record kept kind for kind: held; D3 says so.
- D3 × the destruction gate constraint: held.
- D4 × D3 and the constraints, no `gitexec` in the engine versus `destroy.go` and `housekeeping.go`: **broken**. Finding 4.
- D4 × D7, parsers moving into `gitrepo` without their tests: held.
- D5 × D4, the pushed-path filter's matches as read facts: held.
- D5 × D8 × D7, refusal wording in the core, wording allowed to change, wording tests dropped: held.
- D6 × D10, `doc.go` and the background: held.
- D7 × the D7 acceptance criterion × the cap test: **broken**. Finding 5.
- D10 × PATTERN-fabric-core's entry line: **broken**. Finding 7.
- D9 × D8, error types kept and wording allowed to change: held.
- Open risk × D9, `fabric-branch-and-handle`: held.

**Findings**

1. **MEDIUM** — D1, D7 and the D3 criteria: the broad tests cannot all run unchanged on the merge base.
   - D1 says D7's tests "drive only the exported API … so they run unchanged against the merge base's engine", and the D3/D8 criterion requires them to pass on the merge base.
   - But the D3 criterion has the destruction-gate test refuse "through a runner of a destructive kind". That runner registry does not exist on the merge base, and the lock-interleaving tests likely need internal hooks too.
   - Fix: either drive the gate and lock tests through exported verbs, or take them out of the merge-base harness and the "pass on both sides" criterion.

2. **MEDIUM** — D2 against the locks in D8 and PATTERN-fabric-core's phases: a kept value can go stale across a lock.
   - D2 reads a field "at most once and keeps its value for the run" unless `Reread` names it.
   - A field read in the before-lock phase for an early refusal would then be reused under the verb's lock without a fresh read.
   - PATTERN-gitrepo-client-boundary requires an origin judge to read under the remote-refs lock "from reading origin to its verdict".
   - Fix: D2 drops kept values when a lock is taken, or states that a field read before a lock is read again under it.

3. **MEDIUM** — D3 against D2 and PATTERN-fabric-core's rollback rule: the outcome type has no room for data.
   - D3 says "A runner's result reaches the rule only as its outcome".
   - `fabriccore.Outcome` holds only `Action`, `Class` and `Detail` (`internal/fabriccore/action.go:159`), so it carries no data.
   - Today runners write facts into the steps structs that D3 removes. The engine must also keep "each creation's ownership token for the inverse action", and D3 leaves no place for it.
   - Fix: D3 states where a runner's produced facts go, either outcome fields on the snapshot or engine-held run state, and how the ownership token reaches the inverse action.

4. **MEDIUM** — D4 against D3's destroy gate and the PATTERN-fabric-boundary constraint: the two files that must run git directly are not exempted.
   - D4 bans `gitexec` in every engine file and allows `gitrepo.New` only in the reader and the runner registry.
   - `destroy.go` and `housekeeping.go` hold 43 `gitexec`/`gitrepo.New` sites. PATTERN-fabric-boundary keeps destructive primitives in `destroy.go` and `gc` in `housekeeping.go`, and the record's Constraints repeat that.
   - Moving those calls into `gitrepo` would move destruction and `gc` out of the files the pattern pins.
   - Fix: D4 and its criterion exempt `destroy.go` and `housekeeping.go`, or D10 changes PATTERN-fabric-boundary.

5. **MEDIUM** — the D7 criterion contradicts D7's own decision.
   - The criterion says "every remaining engine test is a broad tier1 test of a list item of D7".
   - But D7 keeps `TestEngineTests_StayWithinTheBuilderCallCap`, which is tier0 (`tiergate.Require(t, 0)`, `builderbudget_test.go:114`) and is no list item. Its tier0 self-test `TestBuilderCalls` sits in the same file, and its fate is unstated.
   - Fix: the criterion excepts the cap guard, and D7 states whether `TestBuilderCalls` stays.

6. **LOW** — D1's rationale for pull's cap of 8 leaves out the weft fast-forward.
   - The rationale counts one fetch and one count per side, one status per side and the warp's fast-forward: 7 processes.
   - `PullWeft` also fast-forwards the weft, which makes 8 with no margin.
   - Fix: name it in the rationale.

7. **LOW** — D10 drops a clause from the PATTERN-fabric-core line without saying so.
   - The new line drops "seams speak fabric's vocabulary", but D10 states only what it adds.
   - Fix: keep the clause, or say why it goes.

**Tool calls**
- grep for the guard tests' files and `tiergate` tier, and for `RemoteFetchRefspecs`'s implementation: my context lacked the cap test's tier and whether a fetch spawns a refspec read.
- grep for `fabriccore.Outcome` and the `gitexec` count in `destroy.go` and `housekeeping.go`: my context lacked the outcome type's fields and those files' git sites.
