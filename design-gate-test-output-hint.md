# lym gate test --tier 3 hides passing tests' output rows and refuses targets without a hint

`gate-test-output-hint` · Task · enhancement, gate, dotnet · draft

Depends on: [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md), [`stale-branch-baseline-halt`](design-stale-branch-baseline-halt.md), [`cold-restore-bytes-in-lym`](design-cold-restore-bytes-in-lym.md), [`farm-refuses-during-deploy-gap`](design-farm-refuses-during-deploy-gap.md), [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md)

Imported from [issue #516](https://github.com/Knatte18/loomyard/issues/516).

An agent running single tier 3 tests to read the rows they print met two gaps in `lym gate test`.

Agent note, quoted:

```
The tier3 command prints only a passing test's summary line, not its `TestContext.Out` rows,
so the first run (C1 on Wemod) passed with no readings, and the leave allowed it once.
Adding `--logger "console;verbosity=detailed"` after `--` fixed the seven later runs.
Also, `lym gate test --tier 3 NORCE.Models.Tests.Slow -- --filter ...` is refused because tier3 takes no targets; the filter alone selects the test.
```

Why abnormal: a passing test's printed output is lost by default, so a run made to read those rows wastes a full, slow run and, as the note says, a one-time allowance ("the leave") before the agent finds the logger flag.
The target refusal is correct, but the agent learned it only by trying.

What to do:
- Name in the `lym gate test` help, or in the tier 3 refusal text, that a passing test's output rows need a verbose console logger passed after `--`, and that tier 3 takes a filter after `--` and no targets.
- Consider a flag that shows test output for passing tests, so the agent need not know the logger syntax.

Provenance: scorecard-pins-at-speed-head/Darn-Write.md