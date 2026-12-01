# Claude accounts: migrate retired keys, pick by quota about to expire, show accounts in the README Settings

`claude-account-followups` · Task · bug, enhancement, claude, config, batten, board, gate · draft

Depends on: [`project-chain-settings`](design-project-chain-settings.md), [`beam-config-migrate`](design-beam-config-migrate.md)

Migrates retired Claude account keys, picks the account whose quota would go unused first,
and shows the accounts, gate slots and farm as rows of the Bolt README's Settings table.

## Retired claude.accounts left every session on the default login

### Seen (2026-12-01)

After `claude-numbered-accounts` landed (`98729944f`), every new Claude session on Neve ran on the default login.
The machine layer still held the retired `claude.accounts` (with weights) and `claude.account_pins`, which now read as absent,
and `claude.registered_accounts` was empty, so `lym claude account show` resolved account none in the prime and every task worktree.
Nothing but a WARN log line said so, and no run stopped.

The orch registered accounts 1 and 2 by hand with `lym config claude --layer machine --set registered_accounts.<n>.windows...`,
unset the retired keys, and set the running task worktrees to account 2 with `lym claude account set 2`.
Both accounts then showed 0 % used, so the most-quota pick has no usage to go on until the status line records some.
Neve's retired keys are gone; the migration is for every other machine that still holds them.

### Built since

`account-rows-at-launch` (`6702002d6`) settles each worktree's account row at every Claude launch.
A fixed number the hub no longer registers refuses the launch, naming the ways forward, and no path falls back to the default login.
A launch on `default` still happens when `beam.account` says `default`, so an empty `registered_accounts` with retired keys left is not refused by itself.

### Idea

When the retired keys are present and `registered_accounts` is empty, migrate them: register each `~/.claude-account<n>` the old list named, keeping its windows.
Seed each account's usage on registration, so the first pick is not blind.

## Pick the Claude account whose quota would go unused first, weighing each reset time

### Seen (2026-12-01)

`claude-numbered-accounts` gives a new worktree the registered account with the most quota left.
The accounts' windows reset at different times, so that pick is unfair:
an account with 40 % left that resets in thirty minutes loses that 40 % unused,
while the pick spends an account with 60 % left that must last four more hours.
The operator pointed this out.

### Idea

Pick by quota that would otherwise go unused: weigh each account's headroom against the time left to its reset,
for both the five-hour and the seven-day window, and prefer the account whose headroom expires soonest while it stays under its thresholds.
An account whose plan lacks a window counts that window as unlimited.
Show the pick's reason where `lym claude account show` prints the accounts.

## Bolt README Settings shows gate slots, farm and the Claude accounts as table rows

### Seen (2026-12-01)

The Bolt README's Settings section is where the operator looks for the hub's live settings.
Its table shows each beam's autonomy, pull-request setting, window and run caps;
gate slots and the default recipe and profiles sit on a loose line below it.
Nothing there names the Claude accounts: after `claude-numbered-accounts` landed, every session ran on the default login for a while and the README gave no sign (the retired-accounts section above).

### Idea

Give the Settings section the hub settings the operator steers by, as table rows rather than a loose line:

- gate slots, and whether the farm is on with its host;
- each registered Claude account on the rendering machine: its number, its five-hour and seven-day use with reset times and the age of the reading, and the account a new worktree gets now;
- a warning row when no account is registered, or when a retired account key is still set.

A per-entry account column is out of scope here.
