```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to a goal point of the decision record and each goal point to the changes that build it.

**Goal points** (the record has no `Added after Discussion` entries and no `## Rulings`):
- G1: fold the pair add's two pushes into one.
- G2: drop the ls-remote where the add just made the branch.
- G3: drop the worktree repair where the add just made the branch.
- G4: read `UnsettledLandings`' first-parent history once per call through the in-process reader, not one log per landing.
- G5: production behaviour stays the same, and the hub builder's fixtures follow.
- Done-when: a pair add costs at most half its git processes today, measured with the git census.
- Also: measure `internal/fabricengine` tier1 git calls in `lym gate report`, before and after.

**Per change → goal point**
- C1 `DropRemoteTracking` reads in process before it runs git (push.go, refscan.go `localConfigHolds`, `configListingInProcess`) → Done-when. It cuts the add's `runTrackingDrop`. No Change bullet asks for it, but it serves the add's process count.
- C2 `HasUnpushed` answers "no upstream" in process (push.go `headLacksUpstreamInProcess`) → Done-when, on the push path the pair add triggers.
- C3 `RepairWorktree` writes the registration in process (worktreewrites.go) → G3, done another way: the repair still happens, now with no git process.
- C4 `FirstParentMessages` returns an empty range with no git (revwalk.go) → G4 and Done-when.
- C5 `CloneQuery.Config`, and the fabric clone switching gc off (setup.go, clone.go) → Done-when: the first add skips two config writes.
- C6 `landingRunsDone` batches all slugs (landing.go) → G4.
- C7 post-checkout hook takes `$PWD` (post-checkout.sh) → Done-when: one git fewer per checkout or worktree add.
- C8 doc.go sentence → forced by C3.

**Per goal point → changes**
- G1: none.
- G2: none.
- G3: C3, partially.
- G4: C6 and C4, partially. The walk is one per call, but it does not go through the in-process reader.
- G5: no fixture change. No production behaviour change is intended.
- Done-when: C1, C2, C3, C5 and C7, but the target is not met (33 vs ≤24, per the summary).
- Also: no change; only the summary's figure.

**Findings**

1. BLOCKING · scope · `internal/fabricengine` (pair add and push path): G1 is not built; the pair add's two pushes stay two.
   - Evidence: the diff has no push change. `internal/fabricengine/spawn.go:122` `SpawnPairPush` still starts the status pusher over the code and records worktrees.
   - The summary's "Design decisions" first bullet explains why, as the writer's own call. The record holds no `Added after Discussion` entry or ruling for it, and no commit carries a `Pattern-Departure:` trailer (`git log` of the range).
   - The rubric's unrecorded-parent-correction route does not apply: the summary does not name this as a parent correction.
   - Fix: build the fold, or defer it to the parent for a ruling on the drop.

2. BLOCKING · scope · `internal/fabricengine` (add's origin probes): G2 is not built; the ls-remote probes stay on every add.
   - Evidence: the diff touches no ls-remote site (`originreconcile.go:155`, `recordsprobe.go`). The summary says "The origin probes stay."
   - Nothing in the record or the trailers records the departure.

3. BLOCKING · scope · Done-when not met: the summary's own census gives 49 → 33 for one pair add, against the ≤24 the goal requires.
   - Evidence: summary "Figures" table and "A pair add still costs more than half its old count."
   - No `Added after Discussion` entry or ruling relaxes Done-when.

4. MEDIUM · scope · `internal/fabricengine/landing.go:186` (`readEndedSet` call in `landingRunsDone`): G4 says "through the in-process reader", but the batched history read still spawns git.
   - Evidence: `readEndedSet` → `readEndedHistoryPage` → `FirstParentPathCommits`, which at `internal/gitrepo/firstparentreads.go:113-121` runs `log --first-parent` through `runChecked`.
   - `landingCommits`' `FirstParentMessages` (landing.go:97) also still runs `git log` for any non-empty range.
   - The summary claims only "once for all the landings" and does not state this departure.

5. LOW · scope · Also clause: the `internal/fabricengine` before/after figure is not the `lym gate report` tier1 measurement the goal names.
   - Evidence: summary "Figures" last line gives 5,819 → 5,466 for "git-backed tests" with no source named.
   - `lym gate report --slug fixture-pair-add-cheap` shows the tier1 `latest` git_calls as 5,060 (measured 17:03, after the 17:01 commits) and holds no tier1 baseline for the "before" figure.

6. NIT · scope · G3 is built as an in-process write rather than a dropped repair.
   - Evidence: `internal/fabricengine/destroy.go:2133` still calls `RepairWorktree`; worktreewrites.go adds a git-dir write.
   - The goal's intent (no git process for the repair) is met, but the changed mechanism is unrecorded beyond the summary.
   - Severity left to the handler.

C1, C2, C5 and C7 trace to Done-when rather than to a Change bullet. They serve the stated aim, so none is raised as unrequested scope.

Tool calls:
- `sed spawn.go` and `grep FirstParentPathCommits`: to check whether the pair push is one spawn, and whether the batched history read is in-process. My context held neither body.

No throwaway repositories created.
