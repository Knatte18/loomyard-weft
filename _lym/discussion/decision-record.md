## Goal

```markdown
Imported from [issue #450](https://github.com/Knatte18/loomyard/issues/450).

## What happened

A tmux-tier test of the tented broker path has to write into the approval store of the user who runs it.
The friction note:

> Tenter's approval store lies under the password database's home, so the test writes one approval entry there per run, and skips where that directory is read-only or the kernel lacks Landlock ABI 9.

## Why it is abnormal

Each test run leaves an entry in the real approval store, outside the test's temporary directories.
Where that directory is read-only the test skips, so the path goes unverified there.

## What to do

Provide a test seam that points tenter's approval store at a temporary directory without letting a sandboxed process redirect it in production.
Failing that, have the test remove the entry it wrote.

Provenance: tented-verbs-via-broker/weaver-11-broker-docs-pattern-tmux-a1.md
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - approval-store-test-seam-not-built (class design, severity MEDIUM, open in rounds 1)
  - removed-entry-never-checked-to-exist (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
