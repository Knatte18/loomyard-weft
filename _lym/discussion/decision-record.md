## Goal

```markdown
## Problem

On 2026-12-19 lym held about 10 GB on Neve with 11-12 runs, 130-160 processes, and the user slice sat at its memory limit all afternoon.
lym is a CLI without graphics; that much memory is a bug.

A sample at 18:50, most runs held: 85 lym processes, 3.1 GB anonymous memory (PSS).

- 33 `lym loom step`, three per run (two plain, one `--until-stop --loop-keeper`), about 55 MB anonymous each.
- One `loom drive`, `loom checklist` and `creel hook-wait` per run, 50-60 MB RSS each.
- `beam dobby`, `gate run-detached`, `gate farm` and `gate test` at 50-320 MB RSS each.

## Scope

1. Heap-profile each long-lived lym process kind above and find what it keeps live:
   loaded config, stencils, board state, parsed records, caches, or the Go runtime's own headroom.
2. Fix each at its cause: free what a waiting process holds before it waits,
   load only what a verb needs instead of the whole hub, and stop keeping a process alive that only waits for another.
3. Where the Go runtime keeps headroom it does not need, bound it for lym's waiting processes.
4. Goal: a process that only waits holds a few MB, and one run's lym processes together hold tens of MB, not hundreds.
5. Measure the anonymous memory of every lym process kind and of one run's processes before and after,
   and state both in the change description.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - goal-profiles-and-before-after-figures-missing (class decision, severity BLOCKING, open in rounds 1, 2)
  - goal-waiting-process-fixes-unbuilt (class scope, severity BLOCKING, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-c79216 -->
- Ruled by parent on 2026-12-19, on finding goal-waiting-process-fixes-unbuilt: Folding wait-only processes and per-verb loading are outside this change
  Follow-up work outside the run, filed as the board note lym-wait-process-fold Fold lym wait-only processes and heap-profile each long-lived kind.
<!-- /lym:ruling parent-c79216 -->

<!-- lym:ruling parent-a0fb4f -->
- Ruled by parent on 2026-12-19, on finding goal-profiles-and-before-after-figures-missing: Heap profiles, gate kinds, after figures and a per-run total are outside this change
  Follow-up work outside the run, filed as the board note lym-wait-process-fold Fold lym wait-only processes and heap-profile each long-lived kind.
<!-- /lym:ruling parent-a0fb4f -->
