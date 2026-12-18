# Settle the stencil texts that disagree and guard against new copies

`stencil-repeats-settle` · Task · enhancement, stencil, pattern · running · Code-Burler-Review

## Source

`docs/research/one-instruction-per-job.md` lists the jobs lym's agent texts state more than once and gives one shared text for each.
This is its task 1 of five that change `contracts/stencils`, which run in series.

## Operator decisions (2026-12-17)

- The rule on a whole tmux-tier run may stand in two places, one for the stencils and one for the orch.
- Weaver reports `OK` over a batch gate failure its cards did not cause, as Webster does, and lists each such failure.
- The orch files a lym bug in LoomYard's own hub on the board, never with `lym selfreport create`.
- The 72-character title cap holds for every change description, stated in the spec and checked by `lym loom validate-description`.
- The scan against new copies starts from a list of today's repeats that may only shrink.

## What to build

Settle the plain disagreements: fix rows 1, 2, 3, 7 and 11 of the report's first table in place, by the decisions above where they apply.
Add the PATTERN entry and the repeated-line check with its shrinking list.
Add the phrase table, with the edit rule as its first row.
It comes first so that no new copy lands while the other tasks run.
