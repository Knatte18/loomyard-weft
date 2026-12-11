## Goal

```markdown
## Seen

On OSL-1046 the operator lifted the Python ban in the DrillOpPlan hub and left that hub's orch with Ctrl+C twice, so it would restart on the new settings.
The watcher relaunched it, but as a fresh session from the last orch note, and the conversation was lost.

This is the documented behaviour (`internal/orchengine/doc.go`, "A session ended in its pane"):
`OrchRestart.Exited` relaunches fresh from `State.LastHandoff` with `RenderExitRelaunchNote` joined to its prompt.
lym already resumes the recorded session elsewhere: `launchOrch` in `internal/orchcli/start.go` resumes `State.SessionID`
with the restart pointer and falls back to fresh only when this machine holds no transcript.

## Idea

Operator decision (2026-12-11): an orch left in its pane comes back as the same session.

- The watcher's relaunch after `StrandExited` resumes `State.SessionID` through `resumeOrch`, as a beam start does,
  so the session picks up changed settings, rules and skills at its relaunch and keeps its conversation.
- It launches fresh only where a resume is refused, as `launchOrch` already does.
- The exit note, telling the operator how to end a beam or the hub, still joins the restart prompt.
- The one-minute guard against a relaunch loop stays.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - exit-note-lost-on-late-resume-refusal (class decision, severity MEDIUM, open in rounds 1)
  - summary-misstates-beam-slug-read (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-299ff4 -->
- Ruled by arbiter on 2026-12-11, on finding F1, at round 1 at Code-Bouncer of run orch-exit-resumes: Accept the gap. The exit note joins the exit relaunch's resume and its missing-transcript fresh fallback, as the board entry asks. The watcher's later fresh restart after a refusal seen at the first turn end stays the shared existing path and carries no note, as before this change.
  Follow-up work outside the run, filed as the board note orch-exit-resume-followup-299ff4 (Exit note on the fresh restart after a late resume refusal).
<!-- /lym:ruling arbiter-r1-299ff4 -->
