# Bolt README Settings shows gate slots, farm and the Claude accounts as table rows

`readme-settings-accounts-gate` · Note · enhancement, board, claude, gate

Depends on: [`project-chain-settings`](design-project-chain-settings.md)

## Seen (2026-12-01)

The Bolt README's Settings section is where the operator looks for the hub's live settings.
Its table shows each beam's autonomy, pull-request setting, window and run caps;
gate slots and the default recipe and profiles sit on a loose line below it.
Nothing there names the Claude accounts: after `claude-numbered-accounts` landed, every session ran on the default login for a while and the README gave no sign (note `retired-accounts-silent-default`).

## Idea

Give the Settings section the hub settings the operator steers by, as table rows rather than a loose line:

- gate slots, and whether the farm is on with its host;
- each registered Claude account on the rendering machine: its number, its five-hour and seven-day use with reset times and the age of the reading, and the account a new worktree gets now;
- a warning row when no account is registered, or when a retired account key is still set.

The per-entry account column belongs to `project-chain-settings`; this note covers only the Settings section.
