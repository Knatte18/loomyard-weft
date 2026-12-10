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

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
