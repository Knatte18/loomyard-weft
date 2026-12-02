# lym runs only on named, numbered Claude accounts and logs each in with one verb

`claude-accounts-named-no-default` · Note · enhancement, claude, config, desktop

## Operator decisions (2026-12-02)

- lym keeps the default login out of its account handling: every session lym starts, an orch's included, runs on a numbered account, `~/.claude-account<n>`, and never on the default `~/.claude` login.
  `~/.claude` stays the shared directory the account directories link their settings, plugins and `CLAUDE.md` from.
- Only the numbered accounts are logged in and kept logged in; they are per machine.
- Two layers of names:
  - On the machine, an account is its number, `1`, `2`, `3`, the number of its directory `~/.claude-account<n>`.
  - In a hub's config and on its board, an account is a letter, `A`, `B`, `C`, the same on every machine.
    Each machine maps each letter to an account number, per hub, and may map two letters to the same account.
    For example, Neve maps `A` to 1 and `B` to 2, while OSL46, with one Team account, maps both `A` and `B` to 1.
- Logging in is one simple step per account: a verb starts Claude with the account's `CLAUDE_CONFIG_DIR` set,
  given the account's number or letter, and asks which account when given none.
  The operator then types `/login`; lym does not inject it, since a login comes about once a month per account.
- lym seeds one launcher per registered account on the machine's desktop, beside the hub launchers, so a login needs no command line.

## Seen (2026-12-02)

The machine's account directories each hold their own login (`.credentials.json`), history and sessions,
and link `settings.json`, `plugins` and `CLAUDE.md` from `~/.claude`.
`beam.account` accepts `default` beside the numbers, and a `default` launch unsets `CLAUDE_CONFIG_DIR`,
so the default login is one more login to keep alive beside the numbered ones.
Account numbers differ from machine to machine, so a hub's config cannot name an account the same way on every machine.

## Idea

- Drop `default` from `beam.account`: it takes `auto` or an account letter.
- The hub's config lists its account letters; the machine layer maps each letter to a number of `claude.registered_accounts`.
- `lym claude login [<letter>|<n>]` starts Claude on that account's config directory for `/login`,
  and lists the accounts and asks when given none.
- `internal/desktoplauncher` writes `lym-account-<n>` beside `lym-hub-<shortname>`, in the same form per platform,
  running `lym claude login <n>`.
  Registering an account adds its launcher, and removing the account removes it.
  The launchers are per machine, not per hub, since an account is the machine's.
- `lym claude run [<letter>|<n>]` starts an operator's own Claude session on an account the same way.
- `lym claude account show` names each account by its letter and number.
