## Goal

```markdown
Imported from [issue #512](https://github.com/Knatte18/loomyard/issues/512).

## What happened

A `lym gate test ... -update` call, meant to regenerate the golden file `settings-golden.json`, went to the farm.
It reported a pass and wrote nothing back to the worktree.
The note from the run:

> Regenerating `settings-golden.json` with `lym gate test ... -update` went to the farm, reported a pass and wrote nothing back to the worktree.
> Only `git status` showed it; `--host local` wrote the file.

## Why it is abnormal

The gate reports success while the effect the caller asked for is lost.
Nothing in the result says that files written on the remote host are dropped, so the agent can go on with a stale golden file.

## What to do

A gate call that passes `-update` to a test binary should run locally, or say that the farm drops written files.


## Also reported

[Issue #513](https://github.com/Knatte18/loomyard/issues/513) reports the same with `lym gate test ... -- -update` on a golden file.

## Scope

Cover any farm run whose tests write files in the tree, not only `-update`.
Copy the written files back to the worktree as the fix, since gate runs stay on the farm; a farm run never falls back to this machine.
Until a write is copied back, the result says the farm dropped it.

Provenance: run-scripts-in-repo-language/burler-code-r2.md, peer-slots-verb/burler-code-r1.md
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - ignored-writes-unnamed (class design, severity MEDIUM, open in rounds 1, 2)
  - summary-omits-unrun-listener-lifecycle-test (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-9d4a99 -->
- Ruled by arbiter on 2026-12-20, on finding F3, at round 1 at Code-Bouncer of run farm-gate-drops-update-files: Accept the bound: a farm run's writes to git-ignored paths are neither copied back nor named. The fixer states that bound in three places, saying that a run on this machine leaves such writes in the worktree: internal/gaterun/doc.go (Stray files section, beside the written-files bound), internal/gatecli/farmdoc.go beside the copy-back lines, and docs/gate-farm.md beside the copy-back paragraph.
<!-- /lym:ruling arbiter-r1-9d4a99 -->
