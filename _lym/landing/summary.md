# Dobby resumes runs a pause stopped once it lifts; holds stay held

A run that a pause stopped stayed stopped after the pause lifted.
The dobby gave a pass at the lift only to a run batten still read as running,
so a run that failed, blocked or shed-paused while the pause covered it waited for the orch or the operator to resume it by hand.
This change makes the dobby resume that run itself.
It also adds a hold: a slug pause the orch sets to keep one run stopped, which the dobby never resumes.

## What changes

- **Lift resume.**
  The dobby keeps each run's pause episode in its state record (`RunState.Pause`).
  While a pause covers a run, the stop the run makes is its hand-back for that pause.
  Once no entry covers the run, the dobby gives it a full pass, at the lift, at a dobby start and on each probe tick,
  for as long as the run still stands at that hand-back.
  The pass resumes the run from its current row.
  Batten already starts its child run with `--no-wait`, so a child driver that has not parked refuses at once,
  the pass ends without blocking the tick, and the next probe tick tries again.
  A restarted dobby reads the episode from the record and answers a lift it never saw.
- **Runs the lift leaves alone:**
  a run another pause still covers; a run that moved off the hand-back; a run that was already stopped when the pause began;
  a run a pause intent still holds; a paused run whose work already reached its parent;
  and a run that any hold covered during the episode.
- **Hold.**
  `pauserecord.Entry` gains `HoldReason` (`hold_reason`).
  `lym tender pause <slug> --hold <reason>` (`tenderengine.PauseRequest.HoldReason`) writes it on a new slug entry.
  If the slug already has a live entry, such as the operator's slug pause or a bolt-hold entry, the reason is set on that entry instead.
  A hold with no slug is refused with nothing written.
  `lym tender resume` with no slug leaves every hold standing, and only `lym tender resume <slug>` lifts one.
  The run then waits for the orch or the operator.
  Refusals and held lines for a hold give the reason and the slug's resume.
  `pauserecord.Coverage.HoldReason` reports a hold that covers a slug.
- **Bolt-hold entry carrying a hold reason.**
  When the adopt's hold clears, `tenderengine.SyncBoltHold` would lift such an entry.
  Instead it turns the entry in place into a hold entry with caller `dobby`, keeping its pause time, sessions and reason.
  No session gets a resume line and the run stays held.
  `BoltHoldReport.Holds` lists these slugs.
  When the hold moves to another machine, the replacement bolt-hold entry keeps the reason.
- The dobby's run listing (`internal/battencli/dobbyreads.go`) now carries three more fields:
  the covering pause's time, whether a hold covers the run, and when batten recorded its newest history entry.

## Design decisions

- **What counts as the hand-back.**
  A hand-back is a stop that differs from the one the run stood at when the dobby first saw the pause.
  The dobby compares batten's state, row, history length and newest entry's repeats; it never matches message text.
  The dobby may first see the pause after the run has already stopped.
  In that case the stop counts only when batten's newest history entry is no older than the covering entry's pause time.
  A stop that adds no history entry and happens before the dobby's first tick under the pause is not resumed.
  This is deliberate: a run stopped before the pause must never be resumed by its lift.
- **Matching by scope.**
  An episode spans every entry that covers the run, whether hub or slug scope, and the lift is the moment none does.
  Lifting the hub entry while the run's slug entry still stands therefore resumes nothing.
  If a new pause covers a run whose earlier lift has not been answered yet, the episode keeps that hand-back.
- **Retry without a cap.**
  The lift is retried on each probe tick until the run moves on.
  A pass that fails is counted and noticed like any failing pass.
- **A hold is sticky for the episode.**
  Once a hold covers the run, the episode is marked held and the lift never resumes it.
  This applies even when the hold was set on the operator's pause after the run stopped.
  It also applies when the slug resume that lifts the hold is the run's last cover.
- **The hold flag.**
  `--hold` is in `internal/tendercli`, because the orch sets a hold through the CLI.
  A hold over a slug that already has a live entry replaces any earlier reason on that entry.

## To check by hand

- The dobby tests use the fake pass spawner, so no test runs a real `lym batten run` over a run left failed or shed-paused after a lift.
  Batten resumes such a run from its current producer (`internal/battencli/arm.go`).
  Read that path once against the failed and paused states the lift resumes.
- The listing's newest-entry time is parsed from the history entry's `last_at`, else `at` (`newestEntryAt`).
  If the time does not parse it reads as zero, and the run is then not resumed by a lift it was first seen stopped under.

## Merge danger

**Door:** one-way
**Blast radius:** dobby

The door is one-way because the change adds `hold_reason` to the pause record and `pause` to the dobby's state record.
A revert leaves both fields in those records.
An older binary then ignores the hold: a resume with no slug lifts the hold, and the dobby forgets the episodes it kept.
