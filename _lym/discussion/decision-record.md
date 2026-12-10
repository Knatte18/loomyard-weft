## Goal

```markdown
## The problem

The hub layer, the per-module files in Bolt's `_lym/config/`, and P0's own config in the prime's weft are two places that both read as hub-wide.
That is redundant and confuses the prime orch.
The config chain that resolves a worktree up through its parents stays as it is.

## Decision (operator, 2026-12-10)

Bolt is P0: the prime's weft config moves into Bolt's `_lym/config/`, and the chain ends there.
Every machine has Bolt.

Rejected: P0's weft holding the config with lym mirroring it to Bolt; keeping both stores and showing them as one layer;
and a full copy per beam with no inheritance.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-10): Every prime weft config file moves into Bolt; the prime keeps no tracked worktree layer

Decision: Q1: all modules, as the darn writer proposed in (1) to (3): the prime gets no tracked worktree layer for any per-worktree module, its stack is template, Bolt _lym/config/<module>.yaml, machine, local; lym config <module> in the prime writes Bolt's file; the per-task chain's P0 place reads Bolt's files; beam's DefaultDenied and hubreconcile's moveBeamDefaultsToPrime go; a reconcile walk folds each prime weft config file into Bolt's file, the prime's value winning on a key both set, commits Bolt, then removes the prime's file and commits the prime. Q2: accept that worktree-wide keys the prime set become the default of every beam and task worktree; no prime-only layer.

Rationale: The operator chose on 2026-12-10 that Bolt is P0 and the prime's weft config moves into Bolt with the chain ending there; that names every prime file, not beam alone. A worktree already resolves up through its parents to the prime, so its keys already reach beams and tasks through the chain; a prime-only layer would bring back the second hub-wide place the task removes. The prime wins a fold because its file is what the hub runs on today.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - prime-fold-drops-held-account-rename (class design, severity MEDIUM, open in rounds 1)
  - prime-fold-unparsable-file-no-way-forward (class design, severity MEDIUM, open in rounds 1)
  - returned-prime-file-never-folded-after-stamp (class design, severity MEDIUM, open in rounds 1)
  - test-fixtures-seed-prime-weft-config (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
