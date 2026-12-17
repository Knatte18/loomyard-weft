## Goal

```markdown
Imported from [issue #480](https://github.com/Knatte18/loomyard/issues/480).

## Seen

Twice on 2026-12-16, on two darn runs in the same hub, the push of `main` was tried while Finalize was still landing the run.
The landing commit was on the local parent branch, but the run had not recorded it yet.
The push was held back, and the orch got this mail from `EXTERNAL`:

> a push of code branch main failed (held_back): unrecorded landing commit <sha> of run <slug>; way forward: run `lym loom resume` in the task worktree of <slug>, which records its landing, or rebase the parent's worktree to drop <sha>, then run `git push` in <prime>

- First run: commit at 12:35:38 local time, failure recorded at 12:35:56.
  At 12:36:05 the child's status read `done`, with no error.
- Second run: commit at 20:45:34, failure recorded at 20:45:46.
  At 20:45:50 the child's status read `done`, with no error.

In the first case `lym tender status` still showed the failed push at 12:36:09.
When next checked, at 13:35, the branch was level with origin and `failed_pushes` was empty.
Nobody in the orch session had resumed the run, rebased or pushed.
The second case had not been followed to its push when this was written.

## Why it matters

The landing was in progress and needed nothing.
The way forward tells the orch to resume a run that is finishing, or to rebase the landing commit away.
An orch that follows the second one drops good work from the parent branch.

## Workaround

Read the child's status before acting on the mail, and leave the push alone when Finalize is running or done.

## Expected

While the run that made the landing commit is still at Finalize, the held-back push waits and is retried without a notice.
A notice goes out only once the run has halted or its driver is dead with the landing still unrecorded.

The cause, a push that races the landing record, is inferred from the times above and not read from the code.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - live-run-landing-seam-untested (class design, severity MEDIUM, open in rounds 1)
  - refusal-recorded-when-run-finishes-between-liveness-reads (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
