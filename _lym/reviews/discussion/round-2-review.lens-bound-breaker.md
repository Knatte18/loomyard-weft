```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked the record's bounds, guards and claims about existing code.

**Claims attacked**
- D6, "the dobby's resume pass sets Park aside, while `lym batten run` and `lym loom resume` do not": **broken**. The dobby's pass is itself a `lym batten run &lt;slug&gt;` process.
- D6 Bound, "parked runs … never outnumber the run places": **broken**. `ahead_of` is written after the start.
- D7 Bound, "the cap counts the cards changed, so one broad entry cannot pass a large change under it": **broken**. An entry that names no card counts as one.
- D5 step 3 and step 4, "the merge-in fast-forwards and meets no conflict … the fast-forward leaves HEAD at the merged tip": **broken** when the local parent is ahead of its upstream.
- D5 step 4, "a re-entry re-runs the capture only when no passed capture on the merged tip exists", and a refused or failed capture is Stuck: **broken**. The capture is a detached child.
- Constraint fact, `--ff --no-commit` fast-forwards: **held**. `fabricengine/merge.go:255` calls `MergeStart(sha, false)`; only Finalize passes `NoFastForward` (`landingshed/finalize.go:699`). The test that pins it is `gitrepo/merge_integration_test.go:290`, which the record does not cite.
- D5 Bound, the reroute budget is per row: **held**. `rerouteCount` filters by `Producer` (`shedengine/reroute.go:16-31`).
- D5 step 1 and step 8, the amendment record is gone after the ring re-approves: **held**. `removeSettledAmendment` removes it once a round starts after it (`loomcli/wiring.go:188-199`).
- Constraint fact, Pending counts an absent slug as met: **held** (`boardengine/dependency.go:54`).
- Constraint fact, `CheckMainCapture` rows and HEAD check: **held** (`driftengine/checkmain.go:24-38`).
- D2, a yield ends the pass with `ExitYield`: **held** (`sheddriver/drive.go:335-337`).
- D2 and Constraints, `state.UpdateJSON` keeps unknown keys: **held** (`state/state.go:77-100,157-179`).
- D5 step 3, running the merge with no status commit: **held**. The merge guard's dirt check reads only the code checkout (`fabricengine/mergeguards.go:108-118`).

**Findings**

1. **BLOCKING · design** · `_lym/discussion/decision-record.md:201-203`
   - **Summary:** D6 tells the dobby's resume pass apart from a hand `lym batten run` by nothing the record names, so the dobby's resume is either refused at Parked or a hand run is not.
   - **Counterexample:** the dobby spawns `lym batten run &lt;slug&gt;` with only `--continue-pass` or `--no-reopen` (`internal/beamcli/dobbydeps.go:1134-1150`). That process runs `battenCLI.refuseByAct` (`internal/battencli/arm.go:682-700,762`) on the same verdict a hand run gets. The inner `lym loom start` and `lym loom resume` re-check through `refuseRestart` with `Aside{ShedPause: true}` (`internal/loomcli/ownercheck.go:107-113,166`; `start.go:546,628`; `resume.go:342`).
   - **Effect:** with Park aside only "in the dobby's resume pass", the parked run is refused in the very process that would reach D5 step 3. Step 3 is the only path that clears the mark with nothing pending, so the run never resumes.
   - **Fix:** name the channel, for example a dobby-only `lym batten run` flag that sets `Aside.Park` and is carried into the inner loom start's `refuseRestart`. State its bound: only the owner machine's dobby passes it, and it sets aside Parked alone. Add a criterion that the flagged pass drives a parked run and an unflagged one is refused.

2. **MEDIUM · design** · `_lym/discussion/decision-record.md:240-242`
   - **Summary:** the bound that parked runs never outnumber the run places breaks within one start pass.
   - **Counterexample:** with `beam.max_runs` = N, take N-1 parked runs, which hold no slot (`internal/dobbyengine/starts.go:323-331`) but carry `ahead_of`, and N free slots. The start pass counts N-1 &lt; N and may start N plan-ahead Bs. None carries `ahead_of` yet, since Ahead-Check writes it only with its verdict (`decision-record.md:82`). Once each reaches Ahead-Check and parks, 2N-1 runs carry `ahead_of` and stand parked with their pairs on disk.
   - **Fix:** make the count include plan-ahead starts already admitted that have no Ahead-Check verdict yet, counted per start within the pass, for example from the dobby state record. Or state the real bound.

3. **MEDIUM · design** · `_lym/discussion/decision-record.md:146-149,156` (D5 step 3 and step 4; D3 line 107 rests on it)
   - **Summary:** the fast-forward premise fails when B's fork point is a local parent tip that origin lacks.
   - **Counterexample:** B forks while the local parent is ahead of its upstream by an owed landing tip. `parentMergeTip` with `takeOwedLocal=false` returns `tips.Upstream` for `ParentAhead` and `ParentDiverged` (`internal/landingshed/parentalign.go:258-273`). B's HEAD then holds a commit the upstream lacks, but the local parent holds it too, so step 3's guard ("a commit its parent lacks") passes. The merge-in is a real merge, not a fast-forward (`gitrepo/merge.go:34-60`), and HEAD becomes the merge commit, not the merged tip. Step 4's capture is then refused by `CheckMainCapture`'s HEAD check (`checkmain.go:36-37`), and D3's Drift-Baseline capture likewise.
   - **Fix:** key step 3's refusal on whether B's HEAD is an ancestor of the merge tip it takes, not on "its parent". Name that Stuck's way forward (wait for or run the owed push, `lym fabric push` in the prime, then `lym loom resume`). Cite `internal/gitrepo/merge_integration_test.go`'s fast-forward row as the pin.

4. **MEDIUM · design** · `_lym/discussion/decision-record.md:151-159` (D5 step 4)
   - **Summary:** step 4 treats the main capture as a call that ends with a result, but the capture is a detached child.
   - **Counterexample:** Drift-Baseline starts the capture as a detached child and returns once the child's record exists, leaving it running under the capture lock (`internal/driftengine/baseline.go:42-46`). Drift-Await waits on that lock (`internal/driftengine/await.go:66`). Step 4 says neither that the row waits for the capture to end nor what a re-entry does with a capture still holding the lock. A re-entry after a crash, a halt or the step 8 reroute finds no passed capture on the merged tip and "re-runs the capture". That capture is refused by the held lock, so the row ends Stuck though the first capture would pass.
   - **Fix:** state that step 4 waits for the capture to end, as Drift-Await's `awaitCaptureEnd` does. State that a re-entry waits on a capture holding the lock rather than re-running it, then reads its record.

5. **MEDIUM · design** · `_lym/discussion/decision-record.md:268,284` (D7 Bound)
   - **Summary:** the cap bounds only the fixer's own claim, not the cards changed.
   - **Counterexample:** one entry naming no card counts as one card (line 268) and can carry any breadth of change. The cards an entry names are the fixer's own report, which Go cannot check against what Plan-Burler-Fix later rewrites in the ring that the `amends-plan` flag routes to. So "one broad entry cannot pass a large change under it" does not hold.
   - **Fix:** restate the Bound as what it is: the cap bounds the cards the fixer names, and the Plan-Review ring re-checks the re-aligned plan. Or bound it in Go, for example count a card-less entry as over the cap unless it covers a card-less gate finding, or compare the re-approved plan's changed cards against the cap.

**Tool calls**
1. Grepped the `refuseByAct` callers and the dobby's `SpawnPass` wiring, to learn which verb the dobby's resume pass runs; the manifest did not hold it.
2. Read `beamcli/dobbydeps.go` `spawnPass`, `battencli/arm.go` `refuseByAct`, and `loomcli/ownercheck.go` `refuseRestart`, for the act-rule check in the spawned pass.
3. Grepped the `refuseRestart` callers, the merge modes in `fabricengine/merge.go`, and `RemoveAmendment`, for the inner verbs' guard, the fast-forward path and the amendment clear.
4. Read the merge dirt guard, `removeSettledAmendment`, and the `NoFastForward` users, to check the status-commit concern and the amendment-clear claim.
5. Grepped drift's `ReviewBase` and `AlignedTip` use and `pairDirtyReason`, to check whether drift's other bases read `pairMergeBase` and what the dirt guard covers.
