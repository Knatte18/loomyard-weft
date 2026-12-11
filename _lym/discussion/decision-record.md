## Goal

```markdown
Seen in the TypeScript sandbox hub trial (docs/research/typescript-hub-trial.md), 2026-12-11.

A task worktree gets no node_modules until the first gate call runs gate.build. The darn writer, before that call, ran `npx tsc --noEmit` in its worktree; npx found no local tsc, downloaded the unrelated registry package `tsc@2.0.4` and ran it, which printed that it is not the TypeScript compiler. The session ran no other type check before committing.

So an agent that checks its own work in a fresh worktree gets no check, and executes a package nobody chose. To weigh: install at worktree creation, run gate.build before the first writer session, or give sessions an npm setting that stops npx from installing.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - docs-overstate-npx-refusal (class consistency, severity MEDIUM, open in rounds 1)
  - gate-config-failure-drops-pane-env (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
