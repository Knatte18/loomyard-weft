# Board README shows the farm as on or off and no account usage

The hub settings table in the board README showed this machine's farm listener address,
such as `on, listening at 0.0.0.0:45027`, and a block of rows for each registered account:
its usage per window, reset times, any usage-limit block, the account a fresh session would take, and account warnings.
The README is pushed to the Bolt remote, which may be a public GitHub repository,
so the table now holds nothing that describes one machine's setup.

## Behaviour changes

- The farm row reads `on` or `off`.
  It no longer names the listener address, and an enabled farm with no listener paired also reads `on`.
- The hub settings table has no account rows: no usage lines, no fresh session's account row and no account warning rows.
  Account usage still shows in a beam's window and in `lym beam status`, which stay on the machine.

## Design decisions

- The rows were weighed one by one, and only those that describe one machine's setup were dropped.
  - The `As read on <machine>.` line stays.
    The machine name is already in the pushed board data as each entry's owner machine,
    and it tells a reader whose machine-layer values the table shows, such as a window placement set by the machine.
  - The entry tables' Account column stays.
    It shows a running task's account letter and number, not usage or reset times.
  - Gate slots, the intake row, the default recipe and the default run profiles are hub settings, so they stay.
- The README is always treated as possibly public.
  Nothing in the repository records whether the Bolt remote is public, so no setting switches the rows back on.
- `HubSettings.Accounts`, the `HubAccounts` type and hubgeom's `readAccounts` are deleted, since nothing else reads them.
  `AccountUsageLines`, `HubAccount` and `HubAccountWindow` stay in `boardengine`, because the beam window's account block uses them.

## Tests

- `TestBeamModes` now enables the farm in the hub's gate file and pairs a listener at `0.0.0.0:45027` in the machine file.
  It expects the farm to read as `on`, and it no longer expects any account data in the hub settings.
  On the code before this change, the farm read as `on, listening at 0.0.0.0:45027`.
- `TestBeamModes_AFailedReadCostsItsOwnValue` drops its account expectation in the same way.

## To check by hand

- Earlier commits on the Bolt remote still hold READMEs with the farm address and the account usage.
  This change stops new renders from adding them; it does not rewrite that history.

## Merge danger

**Door:** two-way
**Blast radius:** board
