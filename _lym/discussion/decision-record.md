## Goal

```markdown
## Seen (2026-12-05, the prime's orch on Neve)

The watcher started a compact cycle on the hard threshold, and the orch wrote its note.
The operator then interrupted the `/compact` in the pane.
`lym orch status` kept `phase: compacting` with `stuck` empty, and a `lym orch refresh` request made after it sat queued as `cycle_request` behind that phase.
No `lym orch` verb moves a cycle out of a phase whose compact will never finish: `withdraw` removes only the pending request, and `stop` resumes the same session at the next start.

## Idea

The watcher notices a compact that ended without completing, such as an interrupted `/compact`, and leaves the `compacting` phase:
it marks the cycle aborted, names the reason in `last_abort_reason`, and takes the next pending request, so a queued refresh then runs.
A compact that has not finished within the handoff timeout counts the same way.
Show it with a watcher test that an interrupted compact followed by a clear request ends in a clear.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - turn-end-abort-guards-unpinned (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
