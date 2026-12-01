# A Claude account number means the same login on every machine

`account-number-same-login` · Note · feature, claude

Depends on: [`project-chain-settings`](design-project-chain-settings.md)

## Seen (2026-12-01)

The board is shared by every machine of a hub, but a Claude account number in an entry's `account` field is resolved on each machine through that machine's own registration.
So `account: 1` may be a team account on one machine and a private one on another,
and work moved to another machine, or done by a second person with lym, can run under a login its project must not reach.
Today one operator works the hubs, so it does not bite yet.

## Operator decision (2026-12-01)

- What an account is, and how much each is wanted, differs per machine: the accounts and their meaning, the thresholds per window, and any weighting.
- Such machine-specific account settings live either only on the machine, never committed, as the `claude` machine layer is today,
  or in the repository keyed by machine name, such as one block for `neve` and one for `osl46`.
- No login data is ever committed: no credentials, tokens or email addresses.

## Idea

Not decided; one option worked out:

- The hub's committed `claude` config names, per number, the login it must be: the `organizationUuid` from the account's `.claude.json`, which holds no email or name.
- Each machine's directory for a number is `~/.claude-account<n>`, derived from the number since `98729944f`,
  and `claude.registered_accounts` on the machine layer lists the numbers the hub may use there.
- Before every launch lym reads the directory's `organizationUuid` and refuses the launch when it differs from the hub's, naming the number and directory; no fallback.
- A verb such as `lym claude account register <n>` writes the id on the first machine and checks it on the others.
