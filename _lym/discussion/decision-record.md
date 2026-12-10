## Goal

```markdown
## Aim

Cut the landing gate's time in `cmd/lym`, rank 7 of `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md` (section "cmd/lym").
About 40 whole-repository guards each walk and parse the module again:
one run parses each production file about ten times and walks the tree 27 times, and twenty guards run serially.

## The change

- `scankit` keeps the module's files and their parsed form for the life of the test binary, built once on first use,
  read-only to every guard.
- The guards that read it call `t.Parallel`.
- No guard's check changes.

## Measure

Before and after: two tier1 calls a side with `--gate` naming a landing key, `cmd/lym` alone, figures in the change description.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - before-after-load-gap-unstated-in-study (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-aa5d67 -->
- Ruled by arbiter on 2026-12-10, on finding F2, at round 1 at Code-Bouncer of run ts-cmdlym-one-parse: Option (a): keep the before and after figures. Next to them, add that the two before runs ran beside other test runs and the two after runs ran alone, so part of the fall is load. Add this in the outcome of docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md and in the Outcome line of its entry in docs/research/README.md (line 473). Retaking the base runs is not required.
<!-- /lym:ruling arbiter-r1-aa5d67 -->
