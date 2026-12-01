# Pick the Claude account whose quota would go unused first, weighing each reset time

`account-pick-by-reset` · Note · enhancement, claude, batten

Depends on: [`project-chain-settings`](design-project-chain-settings.md)

## Seen (2026-12-01)

`claude-numbered-accounts` gives a new worktree the registered account with the most quota left.
The accounts' windows reset at different times, so that pick is unfair:
an account with 40 % left that resets in thirty minutes loses that 40 % unused,
while the pick spends an account with 60 % left that must last four more hours.
The operator pointed this out.

## Idea

Pick by quota that would otherwise go unused: weigh each account's headroom against the time left to its reset,
for both the five-hour and the seven-day window, and prefer the account whose headroom expires soonest while it stays under its thresholds.
An account whose plan lacks a window counts that window as unlimited.
Show the pick's reason where `lym claude account show` prints the accounts.
