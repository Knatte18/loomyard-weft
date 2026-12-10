## Goal

```markdown
## Question

What do the Code-Review rows cost per run now, after these landings:
the fork cache fix `ae0bf43bf`, the setup-context cut `7606aaea2`, and the drop of the code-tests lens with one Code-Review round `9f3c9b021`?
Compare with `docs/research/tokens/spend-2026-12-02/report.md`.

## Cap

- Input: the Claude Code transcripts of the runs that started after `9f3c9b021` landed, up to the run's own start.
  No model runs and no replays.
- Figures per run and per role, priced as in the 2026-12-02 study, so they compare with it:
  Code-Review reviewers, their lens forks, fixers and the bouncer's seed, judge and verify.
- For the bouncer, its setup share per session and the cost a single bouncer session would save.
- The writer runs every program from its own pane.

## Report

`docs/research/tokens/review-spend-<date>/report.md`, ending with the next cuts ranked by saving.
```

## Scope

## Decisions

### Added after Discussion (operator, 2026-12-10): Input window and fixer forks

Decision: The run is held and resumed once more runs have landed under the new profile; its input is the Code-Review sessions of runs that started after 9f3c9b021, up to the resume. Add per fixer session: the fork count, the fork cost and the context size each fork inherits.

Rationale: Two tenter runs do not compare with the 2026-12-02 week. The fixer's forks check its fixes and stay; the figures show whether their inherited context is large enough that a cold checker would cost less.

### Added after Discussion (operator, 2026-12-10): Fixer context and split estimate

Decision: Per Code-Review fixer session report: the context size at each turn, the turn count, the findings it fixed, and each fork with its inherited context and turns. From those figures, estimate the cost of two splits against today's: (a) several cold fixers, each taking a group of the findings; (b) one fixer that forks the fixing work, as the planner does, so its main session and its check forks never carry the fixing history. State which, if any, saves enough to build.

Rationale: The operator suspects one fixer doing everything carries a large context into every turn and fork.

### Added after Discussion (operator, 2026-12-10): Run now on last week's transcripts

Decision: This run measures the fixer now, from the transcripts of 2026-12-03 to 2026-12-10, and reports Code-Review per-run cost after the cuts only as the thin sample it has, marked as such. A follow-up note measures the cost after the cuts once more runs have landed. This replaces the hold in 'Input window and fixer forks'.

Rationale: The fixer has not changed, so last week's transcripts serve; only the cost after the cuts needs new runs.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
