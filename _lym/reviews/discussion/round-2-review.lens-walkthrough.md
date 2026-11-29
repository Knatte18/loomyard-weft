```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end and checked its end state against the decision's own purpose.

**List**

- **D1**: tapestry dependency A at `running · Webster` with no mark, and B a jacquard task. A's status is on the main line from Plan-Bouncer's `on_done` onward, which is now Dependency-Await (D5), so B starts. Purpose met.
- **D2**:
  - Every dependency landed: no record is written. Purpose met.
  - A sent back to Plan-Write: `wait`, park at Ahead-Await. Purpose met.
  - Snapshot plan unapproved: yield, then the dobby's next pass re-calls, then `wait` past `snapshot_wait_min`. Purpose met.
  - Goto back after a verdict: the record is removed. Purpose met.
- **D3**: `wait` verdict, A lands. B parks, then on resume merges (fast-forward), marks the record merged and settled, and sets the aligned tip. Drift-Baseline then reads the merged tip as branch point. Purpose met, except for the merge step's input (F2).
- **D4**: B's card edits a `&lt;unit&gt;#&lt;Member&gt;` that A's snapshot plan creates. It passes while the record is unmerged and is checked against the merged tree after. Purpose met.
- **D5**:
  - Pending A: park. Purpose met.
  - A lands and the dobby resumes: step 3 clears the park mark, then merges. The input the merge guard is handed differs from what the record assumes (F2).
  - Steps 4 to 8: under-cap entries are recorded, then a reroute to Plan-Burler-Review, then Plan-Bouncer's commit seam removes the amendment record (`internal/loomcli/wiring.go:187-199`), then step 1 is Done. Purpose met.
  - A dependency added after a run that has no plan-ahead record: broken (F3).
- **D6**: parked B, dependency lands, the dobby resumes it. Broken: the pass the dobby spawns is `lym batten run`, which D6 says does not set Park aside (F1).
- **D7**: report over the cap. Stuck, hand-recorded entry, resume, step 5 gate and step 8, reroute. Purpose met.
  - Report under the cap with a card-less entry: recorded with amends-plan, then routed. Purpose met.
- **D8**: C depends on B, and B is at Dependency-Await being rerouted. B's mark stays set until its Done after re-approval, then C starts. Purpose met.
- **D9**: Ahead-Check sets `ahead_of`; D3's, D5's, cancel, discard and landing clear it. Purpose met.
- **D10**: glossary line. Nothing to run. Purpose met.

**Findings**

- **F1**
  - Severity: BLOCKING. Class: design.
  - Location: `_lym/discussion/decision-record.md:201-203` (D6, the `runfsm.Aside` `Park` bullet), and D6's resume bullet at line 232.
  - Summary: D6 says the dobby's resume pass sets `Parked` aside while `lym batten run` does not. But the dobby drives every pass by spawning `&lt;lym&gt; batten run &lt;slug&gt;` as a child process. That child judges the run itself with `runAside = runfsm.Aside{ShedPause: true}`, so a resumed parked run is refused in the child. It never reaches D3's merge or D5's step 3, the only places the park mark clears, so the run stays parked forever.
  - Fix: state the channel the resume pass uses to set Park aside, such as a hidden flag on `batten run` that only the dobby's resume passes (the way `--continue-pass` and `--no-reopen` are already hidden). State its bound: only the dobby passes it, and only for a run with nothing pending. Add a Tier1 criterion that the dobby's spawned resume pass reaches the row while a hand `lym batten run` is refused.
  - Evidence:
    - `internal/dobbyengine/loop.go:109-112`: "SpawnPass starts `&lt;lym&gt; batten run &lt;slug&gt;` with the hidden continue and no-reopen flags".
    - `internal/battencli/arm.go:629`: `var runAside = runfsm.Aside{ShedPause: true}`.
    - `internal/battencli/cli.go:278-282`: the existing hidden flags.
- **F2**
  - Severity: BLOCKING. Class: design.
  - Location: `_lym/discussion/decision-record.md:138` and `:145-150` (D5's preamble and step 3), and D3 at line 101.
  - Summary: step 3 clears the park mark in `_lym/loom/plan-ahead.json`, and by the preamble that write is committed only "with the step's own change", which is after the merge. It then runs "Parent-Align's merge step alone". That drops `ParentAlign.Call`'s `CommitStatus`, which exists because the merge guard refuses any tracked modification. The fabric merge refuses a dirty pair, so the uncommitted park-mark clear, and the status file, leave the tree dirty when the merge starts. The merge is then refused, and neither D3 nor D5 names that Stuck or its way forward.
  - Fix: in D5 step 3 (and D3 by reference), state that the row commits the park-mark clear and the run status file before the catch-up and merge, as `ParentAlign.Call` commits status first. The merged-tip mark and the merge record then go in a second commit after the merge. Add the dirty-tree merge refusal to the Constraints' Stuck list with its way forward.
  - Evidence:
    - `internal/landingshed/parentalign.go:135-141` ("the merge guard refuses any tracked modification, so it is committed here").
    - `internal/fabricengine/merge.go:84-89` and `:156-183` (`pairDirtyReason` raising `newMergeGuardError`).
    - Unverified: I did not read `pairDirtyReason`'s body, so I could not confirm it checks the weft (records) checkout as well as warp. The comment at `internal/fabricengine/merge.go:395-418` says the step "mutates both checkouts".
- **F3**
  - Severity: MEDIUM. Class: design.
  - Location: `_lym/discussion/decision-record.md:140` (D5 step 1), and D6's resume bullet at line 229.
  - Summary: D6 says "a dependency added to `depends_on` after Ahead-Check is waited on like any other". But D5 step 1 is Done at once when no plan-ahead record exists, and for a run that settled through D3 it is Done once the record is settled. Two cases follow:
    - A B whose dependencies had all landed at Ahead-Check (so no record exists), and which then gains a pending dependency, builds before that dependency lands.
    - The same holds for a dependency added after D3's settle.
    - The park mark also has no record to live in for the first case.
  - Fix: in D5 step 1, check Pending over B's current `depends_on` before passing. When a dependency is pending, park as in step 2, creating the plan-ahead record to hold the park mark. Otherwise drop D6's claim and state that a dependency added after Ahead-Check is waited on only while a plan-ahead record is unsettled. Add the case to the D5 Tier1 criterion.
  - Evidence: `_lym/discussion/decision-record.md:140-143` against `:228-229`; `internal/boardengine/dependency.go:33-41`.

**Tool calls**

1. Grepped the dobby's `SpawnPass` and the amendment-record removal: needed what process the dobby's resume runs and who clears the amendment record.
2. Read `removeSettledAmendment` in `internal/loomcli/wiring.go:180-200` and the `SpawnPass` wiring: the first grep located them, but my context lacked their bodies.
3. Read the landingshed dirty guards, the resolver seam and the fabric merge lock span: needed what the merge refuses when the tree is dirty.
4. Grepped fabric's pair dirty guard and batten run's hidden flags: needed the merge's dirt check and whether a hidden pass flag already exists.
