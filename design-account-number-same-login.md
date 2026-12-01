# A Claude account number means the same login on every machine

`account-number-same-login` · Note · feature, claude

Depends on: [`board-entry-claude-account`](design-board-entry-claude-account.md)

## Seen (2026-12-01)

The board is shared by every machine of a hub, but a Claude account number in an entry's `account` field is resolved on each machine through that machine's own registration.
So `account: 1` may be a team account on one machine and a private one on another,
and work moved to another machine, or done by a second person with lym, can run under a login its project must not reach.
Today one operator works the hubs, so it does not bite yet.

## Idea

Not decided; one option worked out:

- The hub's committed `claude` config names, per number, the login it must be: the `organizationUuid` from the account's `.claude.json` (no email or name, which are personal).
- Each machine maps the number to its own directory, as today.
- Before every launch lym reads the directory's `organizationUuid` and refuses the launch when it differs from the hub's, naming the number and directory; no fallback.
- `lym claude account register <n> <dir>` writes the id on the first machine and checks it on the others.
