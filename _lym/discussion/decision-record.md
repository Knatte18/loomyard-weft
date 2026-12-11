## Goal

```markdown
`internal/autonomyengine/mailbox.go:57-71`: the mailbox read handles messages in id order and returns the first handling error, so the whole read stays unread and is retried every tick with no bound. `forwardPost` fails for good when the post carries no fallback and no orch is recorded (`mailbox.go:162`) or when its forward file cannot be written. While the read fails, `Tick` (`mailbox.go:46-48`) never writes the tick record.

Every reply and post behind the failing message waits, and after the stale bound the module reads as down, so every run post falls back to the orch as at autonomy off without any notice.

Fix in one line: drop a message that fails permanently or after a bounded count, with a hub event, and abort the read only on a transient error.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - attempt-bound-per-message-not-per-read (class design, severity MEDIUM, open in rounds 1)
  - cadence-claims-mismatch-dobby-loop (class consistency, severity MEDIUM, open in rounds 1)
  - drop-leaves-asker-waiting (class design, severity MEDIUM, open in rounds 1)
  - transient-faults-dropped-immediately (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
