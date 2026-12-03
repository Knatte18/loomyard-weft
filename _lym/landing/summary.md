# Research: a one-shot agent against LoomYard on three landed tasks

Adds `docs/research/one-shot-comparison.md` and its line in the research index.
The study asks what LoomYard's recipes give over one agent given one prompt, with no review and no mechanical gates.
It takes three landed code tasks of rising size (135, 424 and 3118 changed lines),
gives each task's board body to a single `claude-opus-5-5` agent at the landing's parent commit,
and sets the result beside the landed one.

## Findings

- A blind review ranked the landed result better on all three: by one HIGH defect on the small task,
  two MEDIUM on the middle one, and narrowly on the large one.
- The existing tests of every touched package passed on both results for the small and middle tasks.
  On the large task each side failed one package: the one-shot left a test package that no longer compiles,
  and the landed commit shipped a failing guard test that a later landing fixed.
- The landed run's own tests, applied to the one-shot results: 4 of 4 functions pass on the small task,
  none of 1 and none of 27 run on the others, whose packages do not compile with them, largely over differing names.
- One-shot cost $11.65 and 31 minutes over the three tasks, against $54.62 and 418 minutes to LoomYard's finished description.

The report gives the per-task tables, how the tasks were picked, and the limits.

## Design decisions

- The study's worktrees were plain `git worktree`s outside the repository and its scratch directory, since builds under the latter fail.
  Each got a verbatim, untracked copy of the hub's gate config so that tests would run there.
- The small task's one-shot attempt was run a second time, so there were four one-shot agents rather than three:
  the first had no gate config and ran no tests.
  The second is the one measured; the first is reported beside it.
- Ten test calls were made, one more than three per task:
  a compile error in one package of the large one-shot result had kept most of its packages from running.
- One review agent per task was the cap; the large task's reviewer spawned three helpers of its own.
  Its findings are kept, their spend is counted in that review, and the report lists it as a limit.
- The tasks were drawn twice: a first draw over too narrow a pool was replaced after its picks had been seen.
  Two small tasks were passed over because their text asks for a step outside the repository or on another machine.
- Hidden tests that do not compile are counted as not run, with no attempt to adapt them to the one-shot's names.

## Merge danger

**Door:** two-way
**Blast radius:** docs
