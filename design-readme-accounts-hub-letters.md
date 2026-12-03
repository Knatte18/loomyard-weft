# Board README lists machine accounts outside the hub's account_letters

`readme-accounts-hub-letters` · Task · bug, board, claude · running · Code-Burler-Review

Imported from [issue #372](https://github.com/Knatte18/loomyard/issues/372).

## Seen

The hub sets `claude.account_letters: [A]` in its default layer and `beam.account: A` in the prime's beam.yaml.
The machine registers accounts 1 and 2; letter A maps to 1, and account 2 carries no letter of the hub.

The board README's account usage table still lists both:

```
| `A [1]` | 5h 6% used, ... |
| `[2]` | 5h not reported · 7d not reported |
```

## Operator decision (2026-12-03)

Two separate things:

- `lym claude account` lists the Claude accounts registered with lym on the machine, by number: account 1 and account 2.
- The letters A, B and so on are one hub's mapping onto those lym accounts.

## Expected

- `lym claude account show` lists every account registered with lym, by number,
  and makes plain which of them the current hub's letters map to, so an unlinked account does not read as the hub's.
- The board README is the hub's own view.
  With a non-empty `claude.account_letters`, its account table lists only the accounts the hub's letters map to on this machine.
  An account the machine registers for other hubs does not appear there.
- With an empty `account_letters`, listing every registered account matches the key's documented meaning and can stay.

## Why it matters

The README reads as the hub's account set, so a listed account looks linked to the repository when no session of the hub can run on it.
