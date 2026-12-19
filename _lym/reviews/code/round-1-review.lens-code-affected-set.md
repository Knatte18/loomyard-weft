```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked what the diff's changes force outside the lines it touches.

**Per change: the affected set I found, covered or not**

1. **`loomshed.NewVerifyGate` gains a `mergeParent ParentMerge` parameter.**
   - Every caller passes the new argument: `shedrecipe/entries_gate.go`, `shedrecipe/entries_gatefixer.go`, the loomshed integration tests (verifygate, budget, crash, rerun) and `webstercli/verify_parity_integration_test.go`. Covered.
   - The `NewVerifyGate` calls in `websterengine/runlevel.go`, `websterengine/verifygate.go` and that package's tests call websterengine's own function, so they are unaffected.
   - The godoc and the `loomshed/doc.go` line are updated. Covered.
2. **Wording of the findings when the gate merges.** The opening note is followed by `verifyFailureFindings`, which uses `res.BudgetAdviceReturning` (`verifytree/verify.go:210-213`).
   - When the tree is unchanged after the merge, and when the merged tree is still behind its baselines, the findings still say "the branch lacks the landings that set the cost baselines…" with the way forward "send the run back to merge its parent branch…".
   - That contradicts the note the gate just put in front of it. Not covered (F2).
3. **The test stands in for the merge seam.** `verifygate_integration_test.go` hand-writes `ParentMerge`, which production fills only from `landingshed.MergeParentIntoWork`. That is a stand-in under `PATTERN-test-stand-ins` (F1).
4. **`landingshed.MergeParentIntoWork`, `commitStatusAndPickTip` and `mergeTipIn` (new or extracted).**
   - `MergeParent`'s behaviour and doc are kept, and the `doc.go` and file header are updated. Covered.
   - The pause wait's reason text from `parentguard.go:117-119` says "that pause is now cleared". That holds only when the caller sets `ClearPauseAfter`, as `lockEnding` (`stuck.go:79-81`) and `dependencyawait.go:195-198` do.
   - The new path drops `ErrPaused`, and the gate returns plain terminal findings, so nothing clears the pause. Not covered (F3).
   - The inline comment at `parentmerge.go:211` and the dirty-tree way forward assume a head with no work of its own. That is now false for the shared tail. Not covered (F4).
5. **`shedrecipe` now reads `env.Landing` in the verify gate entry.** The `Env.Landing` doc at `shedrecipe/recipe.go:266-269` still says it is "the landing rows' whole-struct passthrough" and that "no field of it is read here". The entry now reads `env.Landing.ParentBranch` and hands the struct to a non-landing gate. Not covered (F5).
6. **Rule documents and commit trailers.**
   - `PATTERN-file-length`: `verifygate.go` has 584 lines. Fine.
   - `PATTERN-test-only-code`: `MergeParentIntoWork` is reachable from main through `shedrecipe`. Fine.
   - `PATTERN-refusal-way-forward`: see F2 and F3.
   - No declared PATTERN changes, and no `Pattern-Departure:` or `Loosened-Check:` trailers.
   - The `Root-Cause:` trailer on 7cdb46e names the gate's terminal handling, which the diff changes. Fine.
   - No stencil carries the budget way-forward wording; a grep of the stencils, docs and pattern directories found none.

**Findings**

- **F1 — BLOCKING, consistency.** `internal/loomshed/verifygate_integration_test.go:138-148`
  - The new subtest hand-writes `ParentMerge`: a scripted git merge and a made-up refusal string, "the parent lock wait was paused".
  - That seam is filled in production only by `landingshed.MergeParentIntoWork`, so this is a stand-in for another repository module, which `PATTERN-test-stand-ins` forbids.
  - Evidence: `pattern/PATTERN-test-stand-ins.md` ("when another module fills the seam in production, the fake simulates that module"), and `shedrecipe/entries_gate.go:315-319`.
- **F2 — MEDIUM, design.** `internal/loomshed/verifygate.go:263-277`, and the `verifyFailureFindings` it calls (`verifygate.go:443-448`)
  - After a merge that leaves the tree unchanged, or a second arrival still behind its baselines, the findings open with "the findings stand on the parent's own baselines" or "merged the parent branch's tip".
  - They then still give the way forward "send the run back to merge its parent branch… then resume it", a step the gate has just done.
  - So the halt names a stale way forward (`PATTERN-refusal-way-forward`).
  - Evidence: `verifytree/verify.go:195-196` and `verify.go:210-213`.
- **F3 — MEDIUM, design.** `internal/landingshed/parentmerge.go:173-177`
  - The new function swallows `parentlock.ErrPaused` and returns the guard's reason. That reason says "that pause is now cleared; way forward: run \"lym loom resume\", which waits in the queue again".
  - The callers that spend the pause set `ClearPauseAfter` on their halt. The verify gate's terminal failure does not, so the `pause_after` for the row stays set.
  - Evidence: `parentguard.go:117-119`, `stuck.go:75-82`, `dependencyawait.go:195-198`, `shedengine/run.go:432-436`, and `loomcli/landingparentlock.go:59-64`. The last shows `PauseRequested` reads `pause_after` for the current producer.
  - Consequence: the message is false, and a resume while the lock is still held halts again at once instead of waiting.
- **F4 — LOW, consistency.** `internal/landingshed/parentmerge.go:210-212`
  - The comment "A commit would make the head hold work of its own, which is refused" and the way forward "remove them… keeping them elsewhere" sit in `mergeTipIn`, which `MergeParentIntoWork` now shares.
  - For that caller the head does hold work, so the stated reason is false. The way forward is fine for the gate.
- **F5 — LOW, consistency.** `internal/shedrecipe/recipe.go:266-269`
  - The `Env.Landing` doc says it is the landing rows' passthrough and that "no field of it is read here".
  - `entries_gate.go:315` now reads `env.Landing.ParentBranch` and hands the struct to the verify gate.

**Tool calls**

1. grep for `NewVerifyGate` callers, file line counts and doc mentions: the manifest lacked the full caller set and the file lengths for `PATTERN-file-length`.
2. `recipe.go:262-272`, `verifygate.go:430-500`, a stencil grep and the `shedrecipe` doc's `Landing` lines: needed the `Env.Landing` doc, the findings renderer and the stencils carrying the advice wording.
3. `pattern/PATTERN-test-stand-ins.md` and `verifytree` `BudgetAdvice`: needed the stand-in rule's text and the exact advice wording.

I created no throwaway repositories.
