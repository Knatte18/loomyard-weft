## Goal

```markdown
Imported from [issue #525](https://github.com/Knatte18/loomyard/issues/525).

## What happened

A weaver had to move a large declaration between files:

> The "Move" of `intentionallyNil` had to be retyped whole (about 230 lines), then quoted whole again to delete it,
> since shell edits are refused and no move verb was offered.

## Why it is abnormal

Shell edits are refused in lym sessions, so a move costs the block's full text twice in output tokens,
and retyping can alter the code it is meant to move unchanged.

## What to do

Offer a lym verb that moves a declaration or a line span between files, or name an existing one in the shell guard's refusal and the weaver's instructions.

Provenance: test-cut-dobby-batten/weaver-14-batten-tier0-rig-wiring-a1.md
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - move-grouped-or-multiname-declaration-fragment (class design, severity MEDIUM, open in rounds 1)
  - move-same-file-detected-by-string (class design, severity MEDIUM, open in rounds 1)
  - move-self-glyph-panic (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
