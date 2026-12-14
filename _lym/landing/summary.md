# Study a darn light run against one plain session on two landed tasks

Adds `docs/research/harness-cost-bench.md` and its entry in `docs/research/README.md`.
The study asks what a darn run with profile `light` costs per landed change against one plain Opus session
doing the same task with no review, and what the darn run's Code-Review catches that the plain session leaves in.

## What it finds

- The two inputs are `kwinplace-untiled-window-covers` (`0a6c3f1b0`) and `pusher-stall-stack-capture` (`761480a03`).
  Each was re-done by one Opus 5.5 session at effort `medium` from its task body, on a branch reset to the landing's parent.
- The darn runs cost 3.6 times the plain sessions, $12.60 against $3.47.
  Per changed line that is 1.75 cents against 0.94 cents.
  The darn writer alone cost about what a plain session cost, so nearly all of the $9.13 difference is review and description.
- The plain diffs keep 8 of the 12 Code-Review findings that apply to them, in full or in part, 5 of them MEDIUM.
  The most important is the kwinplace task's own reported mis-placement, which still happens once a desktop is full.
- The one BLOCKING finding, an orphaned process group, was a defect of the darn writer's design that the plain design does not have.
- The plain pusher diff fails 13 `TestStart` rows of `internal/runpusher`, since it added a spawn-request field the expectations lack;
  the plain kwinplace diff passes its package's tests.

## Design decisions

- The bench branches are `harness-cost-bench-b1` and `harness-cost-bench-b2`, not the names first chosen,
  because the branch-creation command takes only that form from a task session.
- The plain session's brief is the task body plus four standing lines: the skills to load, no `cd`, no test run, and commit when done.
- The bench worktrees were removed once the figures were taken.
  Their local branches stay, because each holds the plain session's unlanded commit (`0208e21b6`, `175b7ca8d`), which the report cites.
- Each finding is judged present or absent by reading the plain diff against it, not by a blind review; the report's limits say so.

## Merge danger

**Door:** two-way
**Blast radius:** docs
