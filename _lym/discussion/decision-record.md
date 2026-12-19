## Goal

```markdown
## Why

`lym gate report --since 2026-12-19` shows the fabric engine as the costliest package by git processes:
about 8,400 at tier1 and 7,000 at tier2.
The broad-flow test rewrites cut 8-36%, because most git processes are started by production code, not by test setup.
`internal/gitrepo/gogit.go` already reads objects in process through go-git with a shared object store.

## Change

- List every `git` process `internal/fabricengine` and `internal/fabriccli` start through `internal/gitrepo` in a tier1 run, grouped by subcommand.
- Move each read among them (rev-parse, cat-file, ls-tree, show, log, for-each-ref, merge-base and the like) onto the in-process reader.
- Keep writes, merges and pushes as git processes.
- Batch a write sequence into one process where git allows it.

## Done when

The fabric engine's tier1 git calls in `lym gate report` fall by half from 8,418, with no test dropped.

## How to run it

The change is wide: split the work by area and hand each to its own subagent, then join their results.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - done-when-git-calls-not-halved (class decision, severity MEDIUM, open in rounds 1, 2)
  - summary-figures-and-checks-stale (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-4c461b -->
- Ruled by parent on 2026-12-19, on finding F1: Accept about 5,400 tier1 git calls for internal/fabricengine, a fall of about 36% from 8,418, as the outcome; the run moves no more reads to chase the 4,209 bar.
<!-- /lym:ruling parent-4c461b -->

<!-- lym:ruling arbiter-r2-da5076 -->
- Ruled by arbiter on 2026-12-19, on finding F1, at round 2 at Code-Bouncer of run git-reads-in-process: Accept 5,404 tier1 git calls for internal/fabricengine (a fall of about 36% from 8,418) as the outcome, applying the parent's ruling parent-4c461b; the run moves no more reads to chase the 4,209 bar, and the fixer has no work for F1.
  Follow-up work outside the run, filed as the board note git-reads-in-pro-followup-da5076 (Cut fixture-setup and transport git in the fabricengine test rig).
<!-- /lym:ruling arbiter-r2-da5076 -->
