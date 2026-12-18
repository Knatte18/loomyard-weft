```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I list what reads or asserts it and whether the diff left it correct.

## Affected set, per change

1. **`LoopSpec.EndedBy` now returns `(LoopEnder, bool)`.** Covered.
   - Implementers: `internal/loomcli/looparm.go:62`, `internal/battencli/looparm.go:47` and the integration helper `internal/shedverbs/loop_integration_test.go:81`. All are updated.
   - Unit test table in `loop_test.go`: updated.
   - Doc sentences at `internal/shedverbs/doc.go:99,122`: consistent.

2. **`runproc.SuspendRole` and the `ender.resumes` field.** Not fully covered.
   - Updated: the list of ending functions in `internal/runproc/doc.go` and the header of `end.go`.
   - Not updated: `pattern/PATTERN-child-processes.md`, under "Run process owner". Its Rule line (line 34), its body (line 37), its bullet list (line 45) and its Enforcement line (line 64) all list the only allowed ends. `SuspendRole` is in none of them (finding F1).
   - Caller: `internal/orchcli/cli.go:398` now uses it. `internal/orchcli/doc.go:127` still says every end goes through `EndRole` (finding F3).

3. **`EndNotice.Resumes`, written to JSON as `resumes,omitempty`.** Covered.
   - It is an additive key, and the tolerant-records rule holds.
   - It is read only through the three `EndedBy` closures.
   - The `TestEnd` row asserts it.

4. **`ResumeStopCause`, the new mark text and `lymEndCause`.** Covered.
   - Consumers: `deadLoopStop`, `loopExitedEarlyStop`, `loopExitStop` and `interruptedError`.
   - The `loomAfterInterrupt` classification is updated (`internal/loomcli/looparm.go:318`) and a `halt_test` row covers it.
   - `reportengine/stops.go:156` and `loomengine/anomaly.go:122` read the result as a deliberate stop, so they need no change.
   - No other Go code matches on the `loop-ended-by-lym` text. The existing `HasPrefix(cause, DeliberateStopCause+":")` check does not match the new cause.

5. **New envelope key `loop.resume_stop`.** Not fully covered.
   - Covered in Go: the `sheddriver` parse, `Stop.ResumeStop`, the doc at `internal/sheddriver/doc.go` and `TestParseDriveStop`.
   - Not covered: `contracts/specs/loom-status-spec.md:155-160` documents each loop key (`hand_back`, `restep_hold`, `deliberate_stop`). It has no section for `resume_stop`, and its `deliberate_stop` text is now wrong (finding F2).
   - The prompt-driven driver stencils (`contracts/stencils/shed/shed-template-driver.md:80,106,109,155` and `shed-template-driver-guide.md:73,75`) list only the old keys. Their rules still hold for prompt-driven runs, which follow the loop's own re-step (`internal/loomcli/looparm.go:66`). No finding.

6. **New `decideDrive` rows for `ResumeStop`.** Covered.
   - The rule list in `internal/sheddriver/doc.go` and the `driverules_test` rows are updated.

7. **`BeamDown` and the `endDobby` behaviour, with their doc and help text.** Not fully covered.
   - Updated: `beamcli` help text, `beamcli/doc.go`, the `orchcli/stop.go` comment and the `orchcli/cli.go` field comment.
   - Callers are not reconciled with those comments: `battencli/cancelcmd.go:453` (`StopBeam`) and `loomcli/pawlwiring.go:226` (the pawl Beam-Down step, which tears the beam down). Neither has a next dobby. The commit message and `summary.md` claim cancel and teardown still end deliberately (finding F4).

8. **PATTERN declared changes.** None are declared, so there is nothing to check.

## Findings

- **F1 — BLOCKING, consistency, `pattern/PATTERN-child-processes.md:34`.**
  - Problem: the "Run process owner" rule says a run's processes are "ended or signalled only via `runproc`'s `End`, `EndSparing`, `EndRole`, `EndRecord`, `EndSubject` or `QuitRecord`". `orchcli`'s `endDobby` (`internal/orchcli/cli.go:398`) now signals through `runproc.SuspendRole`, which the rule does not list. The background says "A site that signals a run's process by any other route is a review finding."
  - What the diff did: it updated `internal/runproc/doc.go`'s list but left the rule document stale. The stale text is at lines 34, 37, 45 and 64.
  - Fix: add `SuspendRole` to the Rule line, the body sentence, the bullet saying what it does, and the Enforcement list. The alternative is to express the resumable end without a new exported entry point.

- **F2 — MEDIUM, consistency, `contracts/specs/loom-status-spec.md:155-160`.**
  - Problem: the spec's `deliberate_stop` section says the key "is set when the loop log marks a lym end of the run's processes as the sender of the loop's signal". After the diff, a lym end that resumes sets `resume_stop` instead, so that sentence is false.
  - The new `loop.resume_stop` key has no section, although every other loop key the drivers read has one. Evidence: `internal/shedverbs/loopenvelope.go:86`, `internal/sheddriver/driverules.go:121`.
  - Fix: narrow the `deliberate_stop` sentence to lym ends that do not resume, and add a "The `resume_stop` key" section: when it is set, that it excludes `deliberate_stop`, and that the Go driver re-steps it within the re-step cap.

- **F3 — LOW, consistency, `internal/orchcli/doc.go:127`.**
  - Problem: the new line 126 says `BeamDown` "ends the dobby through `runproc.SuspendRole`". The unchanged next line still says "Each end goes through `runproc.EndRole`, so no other process of the beam is signalled", which contradicts it.
  - Fix: reword line 127 to say each end goes through a role-scoped `runproc` end (`SuspendRole` for the dobby, `EndRole` for the orch process).

- **F4 — LOW, consistency, `internal/orchcli/stop.go:42` and `internal/orchcli/cli.go:105`.**
  - Problem: the new comments say the dobby's end lets "the worktree's next dobby drive those runs on". But `BeamDown` is also the cancel path's `StopBeam` (`internal/battencli/cancelcmd.go:453`, reached through `internal/battencli/cancel.go:459` after `EndForCancel`) and the pawl Beam-Down teardown seam (`internal/loomcli/pawlwiring.go:226`). Neither path has a next dobby.
  - The commit message says "A cancel, a teardown or a hand-over still ends a loop deliberately". `_lym/landing/summary.md` says "Every other end keeps its notices without `resumes`: cancel, teardown…". Both are inexact, because these two paths reach `SuspendRole` through `BeamDown`.
  - Impact: low. The cancel path ends its runs first, and pawl's `WorkRemains` check (`internal/loomcli/pawlwiring.go:214`) runs before the Beam-Down. Still, the claims and comments do not match the callers.
  - Fix: either have those two callers end the dobby deliberately, or qualify the comments and the summary's claim to name the cancel and Beam-Down paths that reach `SuspendRole` through `BeamDown`.

## Tool calls

1. Grep for the `EndedBy` implementers and for docs, pattern files and stencils naming the changed symbols: my context lacked the docs and pattern files outside the diff.
2. Read `pattern/PATTERN-child-processes.md` lines 28–70 and grepped for a test that enforces its function list: my context had the PATTERN.md summary but not this background's rule text.
3. Grep for other Go matchers of the stop cause and for prompt-driven runs: to check that no other consumer matches on `loop-ended-by-lym`, and how prompt-driven runs re-step.

I created no throwaway repository.
