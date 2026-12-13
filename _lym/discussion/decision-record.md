## Goal

```markdown
Two defects in the burler code fixer's instructions, from issues #448 and #447.

## Per-finding commits sweep in files left staged

A burler code fixer (round 1) commits once per finding.
Files removed with `git rm` for one finding stayed staged,
and the next finding's `git add <paths> && git commit` swept them into its commit.
That commit mixes two findings and does not build alone, and amending is refused in lym sessions.

Fix: in the fixer's commit instructions, require a `git diff --cached --stat` check before each per-finding commit,
or a pathspec commit (`git commit -- <paths>`) that leaves unrelated staged entries out.

Provenance: remove-closed-area/burler-code-r1.md

## The fixer gates only changed packages and misses repository-wide guards

A burler code fixer (round 1) gated only the packages it changed.
Those runs passed while the tree broke the file-length guard, which lives in `cmd/lym`;
only a self-check fork caught it.

Fix: have the fixer's gate step include the packages that hold repository-wide guards (here `cmd/lym`) next to the changed packages,
either in the fixer's instructions or by having `lym gate test` add them.

Provenance: agents-never-write-autorun-files/burler-code-r1.md
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - green-rule-names-no-call-outside-changed-go-packages (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
