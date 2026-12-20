# Fold viewcli's header and actions tests onto one hub

`internal/viewcli` is among the costlier Go test packages by the processes and git calls its tests start.
This change cuts setup work in its tests and touches no production code.

- The header switch test and the inbox action test each built a hub and seeded the same pair of halted runs on it.
  They are now one test, `TestViewHalts_HeaderSwitchesAndInboxActionsAct`, over one hub.
  The package so has one top-level test fewer, and builds one hub and one pair of halted runs fewer.
- `seedRun` no longer pushes the pairs it creates, for any test that seeds through it.
  The view reads a run's pushed pair only when another machine owns the run,
  and the test of that case pushes the run itself.

The header steps run first, as `checkHeaderSwitches`, and leave the autonomy level at `halts` and tenting off.
The inbox steps follow in `checkInboxActions`, each half on a `lym view serve` server of its own.
A failed header step ends the test before the inbox steps.

What the tests of `internal/viewcli` start and hold, measured on the farm:

| | Before | After |
|---|---|---|
| Processes | 493 | 320 |
| Git calls | 482 | 309 |
| Top-level tests | 12 | 11 |

## Merge danger

**Door:** two-way
**Blast radius:** viewcli
