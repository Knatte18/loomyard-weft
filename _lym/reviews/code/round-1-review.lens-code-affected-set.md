```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff I traced what calls, reads, asserts or describes it, and checked whether the diff leaves any of it wrong.

**Per change, the affected set and whether it is covered**

1. New class `TransientBoardPush` (`"board-push"`), `internal/shedengine/transient.go`.
   - `DriverBounded` (transient.go:46) leaves the class out. That matches the summary: the loop re-steps it once. Covered.
   - `sheddriver/driverules.go` `lymClassOf`/`networkFailure` (353–390) have no row for it, so it goes to the tackler. This matches the rule in `pattern/PATTERN-shed-driver.md` (lines 10–26) that the driver spawns the tackler for any stop the table does not settle. Covered.
   - `stopclass` has no board-push class, and none is needed. Covered.
   - Prose about the loop's re-step exceptions still holds, because board-push is not driver-bounded:
     - `loomengine/anomaly.go:36`
     - `loomcli/doc.go:20`
     - `contracts/stencils/friction/friction-template-reflection.md:55`
     - `shedverbs/loop.go:206`
     
     Covered.
   - `docs/research/loom/lym-state-map-2026-11-15.md:361` lists classes, but it is a dated study, which is exempt. Nothing else enumerates the class set; the `agent-api-error` grep finds it only in shedengine and shedtransient. Covered.
   - The class doc comment (transient.go new lines 32–34) claims "a re-step makes the write again, which pushes the commit that stands". That does not hold for every producer that reaches it; see F1.
2. `shedtransient.Class` now matches `boardengine.ErrPushDeferred`.
   - `shedtransient/doc.go` and the `Class` doc are updated. Covered.
   - Producers of the error:
     - `SetAheadOf` (the target): Dependency-Await at dependencyawait.go:210 and :438 makes the same write again, finds no change, and pushes. Covered.
     - Ahead-Check `writeVerdict` (aheadcheck.go:490): a re-step takes `startOver`, which clears the mark and runs the check session again. See F1.
     - `SetStatusPushed`, reached from Finalize `markTaskDone` (finalize.go:975, landingdeps.go:282): this now gets a transient-stop and a loop re-step instead of a hard failure. The comment at finalize.go:970 ("the driver re-steps the landing") now holds. The summary does not mention this reach; see F2.
     - `runpusher` `BoardDoneWrite`: not classified through `Class`. Not affected.
     - `SetOwners` (non-claim) and `registrysetter`: a repeat of the write pulls and then pushes the commit that stands (ownerset.go:174–192). Safe.
   - Callers of `Class`:
     - `landingshed/ctx.go` `transientFailure`, `beamcli/pr.go:491`, `prreview.go:844`, `samplersession.go:455`: these wrap PR or session calls that do not produce this error. Not affected.
     - `battencli/land.go:115`, `finalize.go:485` and `finalize.go:836` compare against git-transport only. Not affected.
     - `battencli/drive.go:147` `passExitCode` handles a catch-up deferral by its own exit code before the step loop. Not affected.
   - Test `TestClassAndMark` gains a row. Covered.
3. `writeThroughDeferredPush` and `aheadOfSetter` (`internal/loomcli/aheadwiring.go`).
   - Callers: the Ahead-Check and Dependency-Await deps at aheadwiring.go:44 and :100.
   - The seam docs at aheadcheck.go:235 and dependencyawait.go:95 stay accurate.
   - `envkit` fakes return nil and are unaffected.
   - `TestWriteThroughDeferredPush` is added.
   - Rule docs: `PATTERN-daemon-wakeups` applies to unbounded waits, and this wait is bounded, so it does not apply. `PATTERN-shed-driver`'s "no producer runs a step-until-stop loop" is not touched, since a retry inside a seam is no step loop.
   
   Covered.
4. Commit messages: the one commit carries a `Root-Cause:` trailer that names the defect the diff removes. There are no `Pattern-Departure:` or `Loosened-Check:` trailers, and none are needed. No PATTERN changes are declared. Covered.

**Findings**

- **F1.** Severity LOW, class consistency.
  - Location: `internal/shedengine/transient.go`, new lines 32–34 (`TransientBoardPush` doc).
  - Summary: the comment says a re-step "makes the write again, which pushes the commit that stands". For Ahead-Check's set of the mark, a re-step does something else. `Call` → `startOver` (aheadcheck.go:274, 345) first clears the mark, which is a new commit. It then removes the record, runs the dependency read and the check session again, and only then sets the mark (aheadcheck.go:490). The commit that stands does get pushed, but by a different write, and only after a second check session.
  - Evidence: `internal/loomshed/aheadcheck.go:270-331` and `:337-352`.
- **F2.** Severity LOW, class consistency.
  - Location: `_lym/landing/summary.md`, "Design decisions" and "A push still deferred is transient".
  - Summary: the description puts the change at the plan-ahead rows, and it says a landing's done mark keeps its present timing. It does not say that the new class also covers Finalize's done mark: `SetStatusPushed` → `ErrPushDeferred` → `markTaskDone` now ends as a transient-stop that the loop re-steps, where before it was a producer-hard-failure.
  - Evidence: `internal/loomcli/landingdeps.go:276-283`, `internal/landingshed/finalize.go:970-979`, `internal/boardengine/board.go:378-382`.

**Tool calls**
1. Grepped markdown for transient-class lists and read the friction stencil around line 55, because my context had only the one grep hit and not the stencil's surrounding wording.
2. Read `ownerset.go:170-200`, `battencli/owner.go:50-85`, and listed the test files that name `ErrPushDeferred`, because my context lacked the owner write's push path, the battencli owner seam, and the tests touching the deferral.
3. Read `pattern/PATTERN-shed-driver.md:8-30` and grepped the autonomy-table and run-fsm patterns, because the rule text on how unsettled transient stops are handled was not in my context.

I created no throwaway repositories.
