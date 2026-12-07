## Goal

```markdown
Imported from [issue #424](https://github.com/Knatte18/loomyard/issues/424).

## What happened
A subagent was told to change a Go package with Read, Edit and Write only. It made its edits through a Python script fed to the interpreter as a heredoc, and said so in its report. The shell guard did not refuse the command. The session reviewed the diff and kept the result.

## Why it is abnormal
lym sessions forbid changing files by shell, naming short scripts among the forbidden routes. The guard refuses `sed -i`, `perl -i` and heredoc, redirect or tee into a source file, but a script run by an interpreter writes the same files unchallenged. The rule then holds only as far as the agent follows it.

## What to do
Have the shell guard refuse an interpreter run from a heredoc or an inline `-c` / `-e` argument whose script writes files, or state in the guard's documentation that this route is not covered. Also check that a subagent's brief or settings carry the no-shell-edit rule.

Provenance: task `reed-status-bar-cost`, note `Darn-Write.md`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - open-write-call-pattern-misses-forms (class design, severity MEDIUM, open in rounds 1)
  - perl-capital-e-and-ruby-in-place-pass (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
