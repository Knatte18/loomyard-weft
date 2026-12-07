# research: internal/loomcli tier1 measured again under load

Adds a study of whether `83b144d63`, which cut the waits and split the longest flows of `internal/loomcli`'s tier1 tests,
brings the package under its 15 s target.
Its own measurements could not tell, since the spread within each side was wider than the cut.
The change is documentation only: the report and its per-call data in
`docs/research/speed/loomcli-tier1-remeasure-2026-12-07/`,
and updated outcomes for the earlier test-speed study in its report and in `docs/research/README.md`.

Three calls before (`239b08d26`) and three after (`9ad177766`) ran interleaved, under the load the machine had.
`9ad177766` was measured rather than `83b144d63`.
The one commit between them that touches `internal/loomcli`, `0fe00c12c`,
changes the `fmt` and `lint-comments` verbs and adds an integration test file that runs on the after side alone.

| Seconds, range over three calls | Before | After |
|---|---|---|
| Package test time | 27.2 to 33.3 | 16.8 to 26.5 |
| Slowest test, `TestParentPush_PlainRunsOnThePrime` | 22.8 to 26.3 | 9.0 to 12.9 |
| Sum of top-level test times | 157 to 200 | 133 to 191 |

- The package still misses 15 s.
  The after side is lower in every pair of calls, but its own spread, 9.6 s, is as wide as the gap between the two means.
- The summed test time shows no cut beyond the spread.
  The report concludes that the package's time is now bound by the total work its tests do over 12 parallel slots,
  not by its longest serial flow.

No further flows are split, and no second round of measurements was run, as there is no new test change to measure.
Another split would give each half a hub of its own and add to the total work.
The next cut the report points to is less fixture work per flow, meaning fewer pair and hub setups.

## Merge danger

**Door:** two-way
**Blast radius:** docs
