# Resume runs after a beam stop under the beam's next dobby

Stopping a beam ended every run loop its dobby drove and marked each one `loop-ended-by-lym`.
The next dobby read that as a deliberate stop and left all those runs halted, `failing 1× in a row`.
The only way forward was a hand-run `shed step <slug> --until-stop`, which starts the run under the operator's own session instead of under a dobby.

A stop of a beam's dobby is now a pause for the runs below it.
The beam's next dobby re-steps them.
A cancel and a hand-over to another machine keep their deliberate stop and leave the run halted.

## What changes

- `runproc.SuspendRole` is `EndRole` with a `Resumes` flag on each `EndNotice` it writes (`resumes`, omitted when false).
  `orchcli`'s `endDobby` calls it instead of `EndRole`, so `BeamDown` marks the loops it ends.
- The loop's signal mark now has a second sender clause for an end that leaves the run to its next driver.
  `shedverbs.LoopSpec.EndedBy` returns a `LoopEnder{By, Resumes}` instead of a string, and `loomcli` and `battencli` fill `Resumes` from the notice.
- Such a stop gets the new cause `loop-ended-by-lym-for-resume` and the loop object key `resume_stop`, never together with `deliberate_stop`.
  The run is still written failed, and its way forward says the next driver re-steps it.
  A halt note for it is classed deliberate, like the existing deliberate stop.
- `sheddriver` re-steps a `resume_stop` stop, ahead of the `deliberate_stop` rule.
  The settle record carries `resume_stop`, and `repairCount` and `lastRestepAt` skip such records,
  so a resume re-step counts toward no re-step cap and starts no cap back-off.
- When the dead loop's envelope cannot be written, the stop printed is stripped of `resume_stop`.
  The pid file stays and the next invocation finds the loop again, so no driver should re-step an unrecorded stop without the cap.
- `contracts/specs/loom-status-spec.md` gains a `resume_stop` key section, and the `deliberate_stop` section excludes the resume case.
  Package docs, the `beam stop` help text and `pattern/PATTERN-child-processes.md` name `SuspendRole`.

## Design decisions

- The resume marker rides on the end notice, which the loop already reads at its signal.
  No new channel to the loop was added.
- A resumed run is not counted against the re-step cap, since each beam stop is an operator action and no failure of the run.
- A run whose beam-stopped loop a caller outside a Go driver reports failed before the next dobby's pass stays halted.
  The run stays halted until another driver acts, and this change leaves that gap open.

## To check by hand

- Stop a beam with runs in flight (`beam stop`, then `beam start`) and confirm the new dobby re-steps each run from the row it stood on.
- A cancel and a hand-over to another machine still leave the run halted.
- The spec's `resume_stop` section matches the keys `internal/shedverbs/loopenvelope.go` emits, and no other stop-key list in the spec omits it.
- The new `orchcli` integration test covers the dobby's end marking its loops for resumption;
  confirm by hand that a full `beam stop` and `beam start` takes that path through to a resumed run.
- A resume re-step shares the settle-records file with capped re-steps,
  so a regression in the `resume_stop` flag would silently count such re-steps against the cap.

## Merge danger

**Door:** two-way
**Blast radius:** sheddriver
