## Goal

```markdown
## Why

The run loomcli-pair-beam-git-cut measured on 2026-12-19 that each `hubforge.AddPair` costs about 46 git processes in `fabricengine.Add`:
two pushes with their transport children, worktree add and repair, ls-remote, and the origin.json commit.
Hub templates hold 1,435 of loomcli's git processes, and every package that builds pairs pays the same.
Separately, `fabricengine`'s `UnsettledLandings` runs `log --first-parent` about 80 times in pairteardown's tests, and the push path fetches again.

## Change

- Fold the pair add's two pushes into one, and drop the ls-remote and worktree repair where the add just made the branch.
- Read `UnsettledLandings`' first-parent history once per call through the in-process reader, not one log per landing.
- Production behavior stays the same; the hub builder's fixtures follow.

## Done when

A pair add costs at most half its git processes today, measured with the git census as `docs/research/git-call-census.md` describes.

## How to run it

Split the work by area and hand each to its own subagent.

## Also

`internal/fabricengine`'s own test rig spends about 1,725 git processes on fixture setup and about 2,163 on transport children (census of run git-reads-in-process, 2026-12-19); the same cheaper add and push path covers them, so measure `internal/fabricengine` tier1 git calls in `lym gate report` before and after as well.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F2 (class decision, severity BLOCKING, open in rounds 1)
  - F3 (class decision, severity MEDIUM, open in rounds 1)
  - F4 (class decision, severity MEDIUM, open in rounds 1)
  - fabricengine-tier1-figures-wrong-source (class consistency, severity MEDIUM, open in rounds 1)
  - in-process-answers-skip-ref-backend-check (class design, severity MEDIUM, open in rounds 1)
  - origin-probes-not-dropped (class decision, severity MEDIUM, open in rounds 1)
  - pair-add-process-bar-unmet (class decision, severity BLOCKING, open in rounds 1)
  - two-pushes-not-folded (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-603b7a -->
- Ruled by arbiter on 2026-12-19, on finding F2, at round 1 at Code-Bouncer of run fixture-pair-add-cheap: Accept one pair add at 37 git processes (from 49) as a gap against the at-most-half bar of 24; the bar assumed the push fold and probe drop that F3 and F4 show cannot be built.
  Follow-up work outside the run, filed as the board note fixture-pair-add-followup-603b7a (Make a first push's tracking-ref and upstream-config writes in process).
<!-- /lym:ruling arbiter-r1-603b7a -->

<!-- lym:ruling arbiter-r1-bd7284 -->
- Ruled by arbiter on 2026-12-19, on finding F3, at round 1 at Code-Bouncer of run fixture-pair-add-cheap: Drop the Change bullet that folds the pair add's two pushes into one: the code and records stores are two local repositories in both layouts, and one push sends from one object store.
<!-- /lym:ruling arbiter-r1-bd7284 -->

<!-- lym:ruling arbiter-r1-a4b247 -->
- Ruled by arbiter on 2026-12-19, on finding F4, at round 1 at Code-Bouncer of run fixture-pair-add-cheap: Drop the Change bullet that removes the ls-remote probe where the add makes the branch: the probe runs exactly then, to find a branch a removed pair left on origin, and production behaviour stays the same.
<!-- /lym:ruling arbiter-r1-a4b247 -->
