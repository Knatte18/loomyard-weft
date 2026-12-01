# Retired claude.accounts left every session on the default login

`retired-accounts-silent-default` · Note · bug, claude, config

## Seen (2026-12-01)

After `claude-numbered-accounts` landed (`98729944f`), every new Claude session on Neve ran on the default login.
The machine layer still held the retired `claude.accounts` (with weights) and `claude.account_pins`, which now read as absent,
and `claude.registered_accounts` was empty, so `lym claude account show` resolved account none in the prime and every task worktree.
Nothing but a WARN log line said so, and no run stopped.

The orch registered accounts 1 and 2 by hand with `lym config claude --layer machine --set registered_accounts.<n>.windows...`,
unset the retired keys, and set the running task worktrees to account 2 with `lym claude account set 2`.
Both accounts then showed 0 % used, so the most-quota pick has no usage to go on until the status line records some.

## Built since

`account-rows-at-launch` (`6702002d6`) settles each worktree's account row at every Claude launch.
A fixed number the hub no longer registers refuses the launch, naming the ways forward, and no path falls back to the default login.
A launch on `default` still happens when `beam.account` says `default`, so an empty `registered_accounts` with retired keys left is not refused by itself.

## Idea

When the retired keys are present and `registered_accounts` is empty, migrate them: register each `~/.claude-account<n>` the old list named, keeping its windows.
Seed each account's usage on registration, so the first pick is not blind.
