## Goal

```markdown
## Why

Many Claude users work one-shot: one agent, one prompt, no review, no iteration and no mechanical gates, and they say it works well.
LoomYard has no figure on what its recipes give over that.
This study measures it on tasks LoomYard has already landed, under controlled conditions.

## Study

Pick three code tasks landed on this hub from 2026-11-20 on, by their landing diff's changed lines:
one under 200, one from 200 to 800, and one over 800.
Leave out docs-only tasks, renames and research tasks.
The report names each task and why it was picked.

For each task:

1. Check out the landing's parent commit in a plain git worktree the study creates with `git worktree add` under `.scratch/`, and removes when done.
2. One-shot: one Claude subagent, model `claude-opus-5-5` at its default effort, gets the task's board body as it stood at release,
   the way a user would write the prompt, and works in that worktree once, with no follow-up prompt.
   It may write and run its own tests.
   No review, no second pass, no fix of its output by the study.
3. Measure the one-shot result and the landed result the same way:
   - the landed run's own added and changed tests, applied to the one-shot result as hidden tests: how many pass;
   - the hub's tests at tier 2 and below on the packages each diff touches: pass or fail per package;
   - one blind review: a fresh subagent, model `claude-opus-5-5`, effort high, reads the task body and both diffs,
     labelled X and Y in an order the study draws at random and records, and lists the defects of each by severity
     without knowing which came from where;
   - the changed lines, wall time and token spend of each, with LoomYard's spend read from the run's records.

Report each task's figures side by side in `docs/research/` with a line in its index,
and say where one-shot was as good, and where it was worse and by how much.
State the limits: three tasks, one one-shot attempt each, and one reviewer.

## Cap

Three tasks; one one-shot attempt per task; one blind review per task.
That is three one-shot subagents and three review subagents in all, and no more.
No `lym` run, pair or board entry is made for the one-shot attempts.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-03): Study worktrees outside the hub

Decision: Create the six plain git worktrees (one-shot and landed per task) under /home/knatte/Code/one-shot-comparison-study/, edit and build in them, and remove each with git worktree remove and its branch when the study is done, before the report is committed.

Rationale: A worktree or build under .scratch is forbidden and fails; a directory outside the hub keeps the study off the hub's own worktrees.

### Added after Discussion (parent, 2026-12-03): Measurement calls capped at 15

Decision: Run lym gate test --tier 2 --host local -C <worktree> <packages> in the foreground, one at a time: per task one on the one-shot result, one on the landed result and one with the landed tests laid over the one-shot result, 9 in all, plus at most 6 reruns of a call that fails for a reason outside the figure; 15 at most.

Rationale: Three tasks by three comparisons is the study's design; the rerun cap bounds flakes under the machine's load.

### Added after Discussion (parent, 2026-12-03): One-shot subagents may run tests

Decision: Each of the three one-shot subagents may run lym gate test --tier 0, 1 or 2 --host local -C <its worktree> <packages> in the foreground, at most 15 calls each, and its brief carries the gate rule with the Bash timeout 3600000.

Rationale: A one-shot agent that cannot test is not the comparison the study asks for.

### Added after Discussion (parent, 2026-12-03): Subagent models, efforts and briefs

Decision: One-shot subagents run opus at effort medium; the blind review runs opus at effort high, as the record says. None of the six briefs names a scribe skill. The one-shot brief is the board body plus the worktree path, how to run tests, and that it reads no git history or refs beyond its checked-out commit and no other directory; the writer checks each one-shot transcript for reads of the landed result.

Rationale: The record's review effort stands over the hub default for this study; house skills would steer the one-shot and the review away from a plain baseline.

### Added after Discussion (parent, 2026-12-03): Gate config in the study worktrees

Decision: The writer writes _lym/config/gate.yaml into each of the six study worktrees only, as a verbatim copy of the hub's gate.yaml, kept out of git through that worktree's info/exclude and gone with the worktree. No hub config changes.

Rationale: A plain git worktree has no _lym, so lym gate test refuses there; a copy gives every study call the hub's own gate settings.

### Added after Discussion (parent, 2026-12-03): Task 1 one-shot runs again with tests

Decision: Run a fresh one-shot attempt for status-line-row-kind with the working test route, under the same brief, model and effort; that attempt is the one measured. The first attempt, which could run only go vet, is kept and reported beside it as an attempt without tests. The cap on one-shot subagents is four.

Rationale: All three measured attempts must have the same means to test, or the comparison across tasks is not like for like; one more six-minute attempt costs little.

### Added after Discussion (parent, 2026-12-03): Follow-up measurement call without internal/reedcli

Decision: Granted: one follow-up call over task 3's one-shot packages minus internal/reedcli, counted against the rerun allowance (9 of 15 after it). For hidden-test call 9, find non-compiling packages first with go vet on named packages, run the call on the rest and count the non-compiling ones as failed; no extra call.

Rationale: Measurement call 7 stopped at reedcli's vet error, leaving 13 packages without a figure; the report needs per-package figures, and a package that no longer compiles is itself a result to report as failed.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
