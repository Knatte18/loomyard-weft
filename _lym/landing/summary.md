# Study why gatecli, loomcli and cmd/lym tests stay slow

Adds one research report, `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md`,
with its data files beside it and its entry in `docs/research/README.md`.
No code and no test changes.

## What the report finds

The report measures the test time of `internal/gatecli`, `internal/loomcli` and `cmd/lym` in 23 calls,
reads where the time goes from the calls and from the code, and ranks the redesigns that would cut it.

- The earlier reports held calls without `--gate` against the targets.
  Those calls run the tests marked `//lym:only`, which no change's own call runs.
  With only the unmarked tests, `internal/gatecli` takes 29.7 s at tier1 against 58.5 and 64.4 s,
  and `cmd/lym` 3.5 s against 19.9 and 20.0 s.
  `internal/loomcli` marks no test and takes 31.5 and 32.6 s.
- `internal/gatecli`'s tests queue for a bound of 12 units on heavy process trees.
  Three farm tests fill it, and six other tests waited 10.9 to 16.1 s for units in one call.
  Without its nine farm tests the package ran 11.5 s.
- `internal/loomcli` has one serial test that waits out a 10 s patience for a `lym loom pusher` process a verb left running.
  Without that test the package ran 24.5 s.
  Its other tests start 34,104 git processes in one tier1 run, 25,691 of them in eighteen landing flow tests.
- `cmd/lym`'s time is 29 whole-repository guards that run at landing or upkeep and share no parse.
- The earlier cuts changed the count of tests and hubs.
  None changed the units the farm tests hold, the count of git processes or the idle wait.

The report recommends, in order of time saved:
running `internal/gatecli`'s four farm-rig tests at landing only (18 s),
ending the pusher in `internal/loomcli`'s fixtures (7 to 8 s),
and cutting `internal/loomcli`'s queue flows to four over prebuilt hubs (an estimated 7 to 9 s).
Four smaller redesigns follow, and each names the coverage it gives up.
The choice among the options for the farm tests is left open, with one recommended.

## Design decisions

- The calls ran with and without a `-run` pattern.
  A group that leaves tests out names every other top-level test in its pattern, so each call's command stays the one the study was given.
- Three calls ran with git's trace2 event target set, to count git processes per test.
  No time in the report comes from a traced call unless it says so.
- Each call ran under bash's `time`, for its CPU seconds.
- `cmd/lym` got one tier2 call, since it holds no tier2 test; 23 of the 24 calls allowed were used.
- One call failed on a tier0 test with a 200 ms real-time bound.
  It stays in the tables, and the test is filed as a bug note.
- Which other runs shared the machine with a call is read from the run records, since the load average at a call's start did not show it.
- What each test builds and checks was read by helper sessions on a smaller model, each over a share of the test files.
  The report marks counts from those readings as read from the code.
- The split of git processes into fixture and code under test is left out:
  the fixture marker is set process-wide while any fixture build runs, and the tests run in parallel.
- The landing call was not run.
  Its figures are tier1 calls over the tests its key would run, and the report says so in its limits.
- No after figures exist, since nothing was changed.

## Merge danger

**Door:** two-way
**Blast radius:** docs
