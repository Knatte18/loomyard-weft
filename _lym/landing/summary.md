# Research: internal/loomcli tier1 measured again under load

Adds `docs/research/speed/loomcli-tier1-remeasure-2026-12-07/report.md` with its data in `calls.tsv`.
It checks whether `83b144d63`, which cut the waits and split the longest flows of `internal/loomcli`'s tier1 tests, brings the package under its 15 s target.
Its own measurements ran at loads where the spread within each side was wider than the cut.

## Findings

- The package still misses 15 s.
  Six calls ran interleaved, before (`239b08d26`) and after (`9ad177766`), at 1-minute loads of 7.8 to 14.9.
  The package time was 27.2 to 33.3 s before and 16.8 to 26.5 s after.
- No serial flow sets the package's time any more.
  The slowest test, `TestParentPush_PlainRunsOnThePrime`, went from 22.8 to 26.3 s down to 9.0 to 12.9 s, and its two 7 s steps now take under 1 s.
- The summed time of the top-level tests shows no cut, 157 to 200 s before against 133 to 191 s after.
  About 160 s of test work over 12 parallel slots on 12 loaded cores is what bounds the package.
- The next cut is less fixture work per flow, meaning fewer pair and hub setups, not more splits:
  a split gives each half a hub of its own and adds work.
- The earlier study's account of `TestParentPush_PlainRunsOnThePrime` holds against the test file:
  12 serial steps over one hub, two of them 7.3 to 7.8 s on the before side.

The 2026-12-07 test-speed study's preamble and index entry now name the `internal/loomcli` cut and link this study.

## Design decisions

- No flow was split further, and no second set of measurements was taken.
  The measurements show no serial flow over 15 s, so a split would only add hub setups.
  With no code change there is no new commit to measure.
- `TestParentPush_PlainRunsOnThePrime` is left as it is and named in the report as the next cut,
  since another change in flight edits its file.
- The after side ran at `9ad177766`, which holds `83b144d63` and one later `internal/loomcli` commit, `0fe00c12c`;
  the report names what that commit adds.

## Merge danger

**Door:** two-way
**Blast radius:** docs
