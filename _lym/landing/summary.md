# Hub account views list only the accounts the hub's letters map to

A hub that sets `claude.account_letters: [A]` on a machine that registers accounts 1 and 2 showed both
in the board README's hub settings table.
No session of that hub can run on account 2, yet its row read as an account linked to the repository.

Closes #372

## What changes

- **The hub's account overview** (`AccountOverview` in `claudeengine`) leaves out every registered account
  that none of the hub's listed letters maps to on the machine.
  It feeds the README's hub settings table, a beam's window and `lym beam status`, so all three show the same set.
  With `claude.account_letters` empty, every registered account still shows, which matches the key's documented meaning.
- **A list that maps to no registered account** adds a warning with its way forward.
- **The next-`auto`-pick reason**, when no registered account is one the hub's letters map to,
  now says that instead of `no registered account holds a login`.
  The pick itself still chooses only among the hub's accounts.
- **`lym claude account show`** keeps listing every account registered on the machine, by number.
  A new line after the worktree's setting names the account number each hub letter maps to and the registered numbers,
  such as `the hub's letters map to A on 1; the registered numbers are 1, 2`.
  An account no hub letter maps to shows as `[2]` alone and says
  `no letter of the hub maps to it, so no session of the hub runs on it` in place of its admission.
- Doc comments, command help, `docs/overview.md` and `docs/reference/claude-accounts.md` follow.

## Design decisions

- The filter lives in the engine's overview, not in the README's mapping in `hubgeom`.
  The overview is read for one hub through that hub's config, and a beam's window and `lym beam status` are hub views too.
  Filtering there keeps those views consistent with the README and needs no new field on the overview type.
- `show` stays the machine's view, since the account command is about the accounts registered on the machine.
  It marks an unlinked account instead of hiding it.

## Tests

- `TestClaude_AccountOverview` gains a row where the hub lists `[A]` over registered accounts 1 and 2,
  and only `A [1]` shows.
  Another row lists `[C]`, which maps to no registered account, and pins the reason and the warning.
- `TestClaude_ShowAccounts` gains a case that pins the `[2]` line's marker and the letter-map line.
  Its other full-output expectations gain the letter-map line too.

## To check by hand

- `docs/overview.md`: the descriptions of the README's hub settings table and of the account block in a beam's window
  should name the hub's accounts, not every account registered on the machine.
- Doc comments in `internal/boardengine/beammodes.go` and `internal/hubgeom/beammodes.go`
  should no longer say the README's account rows cover every registered account.
- The file header of `internal/battencli/overview.go` still says "the machine's Claude accounts" for the block
  that `overviewaccounts.go` draws, which now holds the hub's accounts.

## Merge danger

**Door:** two-way
**Blast radius:** accounts
