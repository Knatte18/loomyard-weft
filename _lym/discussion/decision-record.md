## Goal

```markdown
## Seen

The operator saw runs, such as T11 at Finalize on 2026-11-30, show "waiting on nothing" while nothing visibly happened, and often.
`checklist-waiting-on-nothing` (`cb55e0aa3`) reworded the fallback lines of `checklistWaitLine` in `internal/loomcli/checklist.go`,
but its landing says the cause of the observed case was not traced and the case is not shown fixed.
Its record asked for the line to show what `lym loom status` shows under `waiting`.

## Idea

Trace which state leaves `waitNote` empty for a running run that is waiting, such as a Finalize waiting on the parent lock or a gate slot,
and make the checklist line name that wait, from the same source `lym loom status` reads.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-11-30): Name the unrecorded Finalize waits

Decision: The observed sighting is not traceable, so the fix targets the waits that write no record: the task-branch push riding out a busy push lock writes a wait record the Waiting hook reads, shown as 'Finalize: waiting for the push lock <elapsed>' in both lym loom status and the checklist; and the checklist names the driver's network re-step wait from its DriveWait record instead of 'waiting on a resume'. GitHub merge retries stay out unless they fit the same record with no new mechanism.

Rationale: The checklist and status share one hook, so a 'waiting on nothing' line comes from a wait that records nothing; these are the waits found that do so, and the sighting itself predates cb55e0aa3 and left no trace.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - checklist-drivewait-read-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
