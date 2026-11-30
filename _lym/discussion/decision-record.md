## Goal

```markdown
## Seen

The Weaver tuning change (Sonnet-first ladder, dag batching, slim batch prompts, journal reads, own-package batch gate) landed without its measurements.
Its decision record asked for three before-and-after figures on one bench run:
the start-of-batch context, the re-read tokens, and the test time per batch.

## Parent decision (2026-11-29)

The orch, as the run's parent, moved these measurements out of `weaver-tuning` into this note:
`weaver-tuning` lands without them, and its reviewers do not raise them again.

## Idea

One Weaver bench run of the landed change on the same bench plan as `docs/research/weaver-bench-revised.md`,
compared with that document's `sonnet[medium]` Weaver row as the before figures.
Report the three figures per batch and in total, with the batch count and the dollars, in a results document beside the bench.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-11-30): Who runs the tuned Weaver bench and its limits

Decision: The orch created the pair weaver-bench-tuned (/home/knatte/Code/loomyard-LYMHUB/weaver-bench-tuned) from this task's worktree. This task's agent sets it up and runs it as b4 was run: the tree of 6d3a916f4 committed on a current main commit, the archived plan and decision record of the landed board-viewer-server run, moved straight to the implementer row with implementer Weaver, shipped defaults (ladder sonnet[medium], opus[medium]; batch_profile dag), a pause after that row. Exactly one run; no review rows. Then the agent writes the report and tells the orch when the pair can be removed.

Rationale: Operator approved one bench run (2026-11-30); bench pairs are made by the orch from the task's worktree and run by the task's agent.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
