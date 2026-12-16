## Goal

```markdown
Imported from [issue #466](https://github.com/Knatte18/loomyard/issues/466).

**Seen:** `lym creel inject` from an `EXTERNAL` caller typed a line into an orch's pane that claimed to come from another hub's orch, standing in for the operator. Mail from that hub is stamped untrusted, but the injected line carried no `[creel]` stamp. At autonomy `off`, the orch took it for the operator's input and recorded decisions on three runs before it found the sender in `lym creel log`.

**Workaround:** look up an unexpected pane line in `lym creel log` before acting on it.

**Expected:** an injected line carries its sender and trust stamp, as mail does, so an orch can tell it from the operator's own typing.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - bare-slash-check-lets-sender-words-through (class design, severity MEDIUM, open in rounds 1)
  - trust-sentence-misdescribes-inject-line (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
