# Board README: drop the farm address and account usage

The board README is pushed to the Bolt remote, which can be a public repository.
Its hub settings table showed rows that describe one machine:
the farm's listen address and port (`on, listening at 0.0.0.0:45027`) and every registered account's usage with its reset times.
The README now renders neither.

## What changes

- The Farm row reads `on` or `off` alone.
  `hubgeom.farmText` no longer appends this machine's listener, and the "no listener paired" variant is gone with it.
- The hub settings table drops its account rows:
  each account's usage lines, the row naming the account a fresh session gets, and the warning rows.
- `boardengine` loses the types and code that fed those rows:
  `HubSettings.Accounts`, `HubAccounts`, `HubAccount.Name`, the account row labels, `noAccountText` and `boardView.accountRows`.
  `hubgeom.readAccounts` goes too, so `BeamModes` no longer reads the accounts.
- `AccountUsageLines` and `hubgeom.ReadAccountOverview` stay.
  The accounts block of a beam's window and `lym beam status` still uses them, so account usage remains visible on the machine.
- `docs/overview.md`, `docs/reference/claude-accounts.md` and the `boardengine` and `hubgeom` package docs describe the README without these rows.
  The accounts reference now places the accounts block in a beam's window and `lym beam status` only.

## Design decisions

- The README keeps the machine name row and the per-beam account columns.
  The machine name is a plain label.
  The Account and Tasks' account columns show configured letters and their source, not usage.
- The rows are deleted, with no setting to bring them back.

## To check by hand

- `docs/reference/claude-accounts.md` and `docs/overview.md` carried account rows the README no longer has.
  Both were rewritten in this change; confirm no other passage still describes account rows in the README.
- The previous README, with the address and the account usage, is already in the history of any Bolt remote it was pushed to.
  This change does not rewrite that history.
  Decide whether the public remote's history needs purging.

## Merge danger

**Door:** two-way
**Blast radius:** board
