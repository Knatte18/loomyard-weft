## Goal

```markdown
Imported from [issue #307](https://github.com/Knatte18/loomyard/issues/307).

## What happened

A test added by an early Webster batch broke the tier guard `TestTierTags_OneTierPerTestFile` (`cmd/lym/tiertags_test.go`).
No card or batch gate reported it.
A later batch's implementer noticed the failure outside its own batch, and no batch owned the fix.
It was fixed only by the Parent-Align merge fixer, after the landing gate failed.

## Why it is abnormal

The guard is marked `//lym:only parent-align finalize`, so skipping it in earlier gates is the configured behavior.
The cost is that a violation any batch can introduce, and that a source scan detects, surfaces after Webster has finished,
where it takes a fixer session and a second landing gate run to clear.

## What to do

Decide whether cheap source-scan guards such as this one should also run in the batch gate, at least over the test files the batch changed.
If the `//lym:only` restriction is intended to stay, close this.

---
Provenance: task `landing-queue-batch`, notes `webster-master.md`, `11-fabric-lock-backstop.md`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F5 (class decision, severity LOW, open in rounds 1)
  - gate-slot-parity-list-bullet-order (class consistency, severity MEDIUM, open in rounds 1)
  - tiers-lint-config-load-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
