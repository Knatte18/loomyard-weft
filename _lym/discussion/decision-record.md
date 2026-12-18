## Goal

```markdown
Imported from [issue #484](https://github.com/Knatte18/loomyard/issues/484).

## What happened

A run halted `failed` at Code-Burler-Review (anomaly `producer-hard-failure`).
The review fork's command was a test loop that matched a pattern with `grep` against example command strings fed through a quoted heredoc (`done <<'LIST'`).
One of the example strings was a `git mv` line, such as `git mv app/s /r/_lym/s`; the script executed no git command.
`shuttleengine` reported the fork as having run a git-mutating command, and its way forward asked for an inspection and undo of changes that never happened.

## What to do

Have the fork-command check treat a heredoc body as data unless the heredoc feeds a shell, and add this case to its tests.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - heredoc-misread-delimiter-hides-rest (class design, severity MEDIUM, open in rounds 1)
  - heredoc-unquoted-body-substitution-unread (class design, severity MEDIUM, open in rounds 1)
  - shell-code-runner-detection-gaps (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
