# cmd/lym guards share one parse and run in parallel

`ts-cmdlym-one-parse` · Task · enhancement, cli, testkit · running · Code-Burler-Review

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
