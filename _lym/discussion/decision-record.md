## Goal

```markdown
## Seen (board tidy 20261205T182936Z)

`orch-resume-skips-role-inject` (`0312ee037`) closed Code-Review by an automatic accept on budget, and its record keeps two MEDIUM findings as open risks.
`role-change-report-consumed-by-unread-renders`: the reread notice has no state of its own.
It exists only while a role file is newer than `State.LaunchedAt` (`roleFilesChangedSince`, `internal/orchengine/prompt.go`).
If a restart line is lost before the session reads it, and a later launch moves `State.LaunchedAt` past the change, the role change is never reread.
`resume-mid-clear-cycle-skips-role`: the phase list that forces a reread inside a clear cycle may be wrong at its edges.
Since `orch-role-render-active`, the role files follow the worktree's config, so a config change can also call for the reread,
and a file's time moves only when its text changes.

## Idea

Check which launch updates `State.LaunchedAt`; if a lost restart line can drop a role change, keep the reread owed in the orch's state until a session has been handed it.
Check the phase list against the clear cycle's steps.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - auto-compaction-owes-reread-only-after-hold (class design, severity MEDIUM, open in rounds 1)
  - reset-for-fresh-launch-reread-fields-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
