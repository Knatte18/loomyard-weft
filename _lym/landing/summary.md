# Hub account views list only the accounts the hub's letters map to

A hub that sets `claude.account_letters: [A]` on a machine that registers accounts 1 and 2 showed both in the board README's hub settings table, `[2]` included.
No session of that hub can run on account 2, so the row read as an account linked to the repository when it is not.

## What changes

- **The hub's account overview** (`claudeengine`'s `AccountOverview`) leaves out every registered account that none of the hub's listed letters maps to on the machine.
  It feeds the README's hub settings table, a beam's window and `lym beam status`, so all three now show the same set.
  With `claude.account_letters` empty, every registered account still shows, which matches the key's documented meaning.
  The next-`auto`-pick row is unchanged: it already chose only among the hub's accounts.
- **`lym claude account show`** keeps listing every account registered on the machine, by number.
  A new line after the worktree's setting names the account number each hub letter maps to and the registered numbers,
  such as `the hub's letters map to A on 1; the registered numbers are 1, 2`.
  An account no hub letter maps to shows as `[2]` alone and says `no letter of the hub maps to it, so no session of the hub runs on it` in place of its admission.
- Docs follow: the account keeper interface, the package docs of `claudeengine`, `hubgeom`, `boardengine` and `beamcli`, the `claude account show` help text, and `docs/reference/claude-accounts.md`.

## Design decisions

- The filter lives in the engine's overview rather than in the README's mapping in `hubgeom`.
  The overview is read for one hub through that hub's config, and the beam window and `lym beam status` are hub views too.
  Filtering there keeps all three views consistent and needs no new field on the overview type.
- `show` stays the machine view, as the account command is about the machine's registered accounts.
  It marks an unlinked account instead of hiding it.

## Tests

- `TestClaude_AccountOverview` gains a row where the hub lists `[A]` over registered accounts 1 and 2: only `A [1]` shows.
  On the old code the row fails, since `[2]` shows too.
- `TestClaude_ShowAccounts` gains a case for the same setup that pins the `[2]` line's marker and the letter-map line.
  The existing full-output cases also expect the letter-map line.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
