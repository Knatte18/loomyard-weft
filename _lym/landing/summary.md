# Fold viewcli's header and actions tests onto one hub

Most of `internal/viewcli`'s test processes are git calls from building hubs and pairs and pushing them.
This change cuts them in two ways, and changes only test files.

- `seedRun` no longer pushes the pairs it builds.
  The view reads origin only for a run that another machine owns,
  and the one test with such a run, `TestListHubs`, still commits and pushes that run on its own.
- The header-switch test and the inbox-action test each built a hub and seeded the same two halted runs on it.
  They are now one flow, `TestViewHalts_HeaderSwitchesAndInboxActionsAct`, over one hub,
  with each half on a server of its own.
  The header steps run first and leave the autonomy level at `halts` with tenting off, as they found it.
  The inbox steps follow, and a failed header step ends the flow before they start.

Every check the two tests made is kept.
They are now `checkHeaderSwitches` and `checkInboxActions`, and both read the hub under the shortname `halts`.

| `internal/viewcli` | Before | After |
|---|---|---|
| Processes | 493 | 320 |
| Git calls | 482 | 309 |
| Top-level tests | 12 | 11 |

Before is the package's recorded cost floor, and after is one run of its tests on the change, where all 23 passed.

## Left as they are

- `TestListHubs` and `TestRunPanels_ShowARunsRowsAndRecords` each need run states that would show up in the other's panels and inbox counts.
  Sharing a hub between them would save one hub copy, which costs one git call, so they stay apart.
- The serve and dev-open tests build a hub and no pair, so merging them would save about one git call.

## Merge danger

**Door:** two-way
**Blast radius:** viewcli
