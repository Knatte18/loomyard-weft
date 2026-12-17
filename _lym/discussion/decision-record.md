## Goal

```markdown
## Seen

A `git commit -m` of one changed file takes about 201 ms through the git shim and the broker, against 5 ms with the real git
(`internal/gitshim` package doc, Neve, 2026-12-14).
For one commit, `internal/fabricengine/hostgitrequest.go` reads the facts its admission judges:
the own branch, HEAD and unfinished operations;
for a stage, a walk of the worktree for nested repositories under the ignore rules;
for a reset, or a move of the branch, the floor (origin's tip or a merge base) and the reflog.
It then runs the stage, the commit and the compare-and-swap of the branch, each a git CLI process,
and reads the commit's line to print as git does.
The shim runs the repository's commit hooks inside the tent first, and each forwarded step is one round trip to the broker:
`commit -a` is two.

## Idea

Make the brokered commit fast while keeping it synchronous:
the agent's next `git status`, `git log`, commit and gate all read the commit, and a refusal must reach the agent at once.
Writes stay on the git CLI, for the reasons `internal/gitrepo/doc.go` gives.

The aim is a plain commit that costs about one git process and one local socket round trip.
Before it answers, the broker needs only the caller's own branch, read once per session from its worktree and kept,
and a branch move forward from the tip it read, which the compare-and-swap of the ref settles in the same step.
Each other check runs only for the operation that needs it, or after the answer when it guards nothing:
the unfinished-operation check is a stat of a few files,
the floor and reflog checks belong to an operation that can move the branch backwards,
the walk for nested repositories belongs to `add` and keeps its answer until the worktree changes,
and logging runs after the agent has its answer.

Measure first where the time goes, step by step, the hooks apart from the broker.
Then cut what the measurement shows costs most.
Candidates to start from:

- one broker round trip for a stage and its commit;
- the facts read in-process, as HEAD, the own branch and refs already are,
  and the floor and reflog checks only for an operation that can move the branch backwards, never for a plain commit;
- no walk for nested repositories on a commit of an index already staged, only on `add`;
- one git process for the commit, in place of several small ones.

The run looks for other causes and fixes beyond this list on its own,
and its change description gives the figures before and after.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - gitshim-doc-figures-from-different-setups (class consistency, severity MEDIUM, open in rounds 1)
  - whole-commit-and-hooks-not-measured (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-2ceaf8 -->
- Ruled by arbiter on 2026-12-17, on finding F2, at round 1 at Code-Bouncer of run gitshim-faster-commit: Accept that the Figures table covers the host's part of the commit alone. The diff changes only that part, so the whole commit's before/after delta equals the host delta, and the change description says plainly what it leaves out.
  Follow-up work outside the run, filed as the board note gitshim-faster-c-followup-2ceaf8 (Measure the whole brokered commit step by step).
<!-- /lym:ruling arbiter-r1-2ceaf8 -->
