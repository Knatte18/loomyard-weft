# lym runs only on named, numbered Claude accounts and logs each in with one verb

`claude-accounts-named-no-default` · Note · enhancement, claude, config

## Operator decisions (2026-12-02)

- lym keeps the default login out of its account handling: every session lym starts, an orch's included, runs on a numbered account, `~/.claude-account<n>`, and never on the default `~/.claude` login.
  `~/.claude` stays the shared directory the account directories link their settings, plugins and `CLAUDE.md` from.
- Only the numbered accounts are logged in and kept logged in; they are per machine.
- A hub names its accounts with universal names, such as `primary` and `secondary`, the same on every machine.
  Each machine maps each name to an account number, per hub, and may map two names to the same account.
- Logging in is one simple step per account: a verb starts Claude with the account's `CLAUDE_CONFIG_DIR` set,
  given the account's number or name, and asks which account when given none.

## Seen (2026-12-02)

The machine's account directories each hold their own login (`.credentials.json`), history and sessions,
and link `settings.json`, `plugins` and `CLAUDE.md` from `~/.claude`.
`beam.account` accepts `default` beside the numbers, and a `default` launch unsets `CLAUDE_CONFIG_DIR`,
so the default login is one more login to keep alive beside the numbered ones.
Account numbers differ from machine to machine, so a hub's config cannot name an account the same way on every machine.

## Idea

- Drop `default` from `beam.account`: it takes `auto` or an account name.
- The hub's config lists its account names; the machine layer maps each name to a number of `claude.registered_accounts`.
- `lym claude login [<name>|<n>]` starts Claude on that account's config directory for `/login`,
  and lists the accounts and asks when given none.
- `lym claude run [<name>|<n>]` starts an operator's own Claude session on an account the same way.
- `lym claude account show` names each account by its name and number.
