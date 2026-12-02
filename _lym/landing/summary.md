# Claude accounts: migrate retired keys, pick by expiring quota, show rows

A machine file that still held the retired `claude.accounts` list left every Claude session on the default login with only a log warning.
The most-quota pick also ignored when each window resets, and the Bolt README's Settings section said nothing about accounts.
This change fixes all three.

## What changes

**Migration of the retired keys** (`claudeengine/accountmigrate.go`).
A Claude launch, or an account verb that is told an account directory, now migrates the machine file when it holds `claude.accounts` and registers no account.
- Each entry of positive weight whose `config_dir` is `~/.claude-account<n>` registers `n` with its windows.
- Usage recorded under the entry's name seeds `n`'s usage, so the first pick is not blind.
- The retired list is then removed, and so are `claude.account_pins` when the file held them.
  The pins have no counterpart; `beam.account` in `beam.yaml` replaces them.
- A list that names no numbered directory is left as it is, with its warning.
- A migration that fails is logged and the load goes on with the retired keys read as absent.

**Pick by quota that would go unused first** (`claudeengine/accountpick.go`).
The `auto` pick no longer takes the lowest use.
- A window's headroom is its threshold, or 100 without one, less its used percentage.
- Its pace is that headroom over the hours left to its reset, and an account's pace is its fastest window's.
- The fastest account wins, a tie going to the lower number.
- A window that has a longer window with a reading ahead of now gets no more headroom than the longer window has left.
- A window whose reading has reset, and every window of an account with no reading, counts as fresh.
- A window an account with readings never reported counts as unlimited and sets no pace.
- `lym claude account show` names each account's fastest window and, on its last line, the account a new `auto` worktree would take with the reason.
- Status line readings now stamp each window with the time it was read.

**README Settings rows** (`boardengine/beammodes.go`, `hubgeom/beammodes.go`).
The loose line under the Settings table becomes table rows:
- the gate slots, the farm with its host, the default recipe, and each recipe's default run profile;
- one row per Claude account registered on the rendering machine, with each window's use, reset and reading age, or that the account has not reported the window;
- a row naming the account a new `auto` worktree gets and why;
- a warning row when no account is registered or a retired account key is still set.

`hubgeom` reads the accounts through the engine registry's account keeper (`shuttleengine/accountkeeper.go`) and maps its overview into the board's own types.
`gate.farm` is now read alongside `gate.slots`.
A per-entry account column is not part of this change.

Docs updated: `docs/overview.md`, `docs/reference/claude-accounts.md`, and the package docs of `boardengine`, `hubgeom` and `claudeengine`.

## Design decisions

- The migration runs on a launch or account verb rather than in `hubreconcile`, so a machine is repaired at the first use after the update with no separate step.
- Pace is headroom per hour to reset, so 40 % left resetting in thirty minutes goes before 60 % left that must last four more hours.
- The retired list is deleted only after the registrations and seeds are written, so a partial failure leaves the list in place for the next run.

## To check by hand

- Run a Claude launch on a machine whose machine file still holds `claude.accounts` with weights and pins, and confirm the accounts register, the usage seeds, and the retired keys are gone.
- Render the Bolt README on a hub with two accounts that reset at different times and confirm the rows and the named pick match `lym claude account show`.

## Merge danger

**Door:** one-way
**Blast radius:** claudeengine
