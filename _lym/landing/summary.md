# Board views show the account a running task runs on, as `A [1]`

Every board view now shows, for each task whose worktree holds an account row on the rendering machine, the account its sessions run on.
The cell is the row's account number with the hub letter that maps to that number now, such as `account A [1]`.
When no hub letter maps to the number, the cell reads `account [1]`.
The views are `lym board list --text`, the README's Account column and each entry's head in `board.html`.

Before, `list --text` showed only the resolved setting, such as `account 1 (inherited)`, and added `runs on 2` when the row differed.
A task running on the account it inherited showed no account it ran on, and no view showed the hub letter.
A letter's number is the machine's map and can change, so a bare number did not say which account a task used.

## What changes

- A task with no row on the rendering machine, a note and a project show no account.
  An open plain project still names its account in its facts line.
- The setting a row was resolved from, the `(inherited)` marker, the `auto → B` form and the unresolved-beam text are gone from the views.
  `lym claude account show` in the worktree prints the setting and the letter recorded at launch for backtracking a pick.
- A row that does not read shows `account not read`, with one warning per listing or render.
- `hubgeom.ListedAccounts` now takes the task slugs alone.
  It no longer walks the project chain or the settings lookup, so the `ListedEntry` type and the board read it needed are removed.
- `boardengine.ListedAccount` holds `Number`, `Letter` and `Unread`.
  `ViewEntry.Account` is empty for an entry with no such account instead of falling back to the entry's own account field.
- `docs/reference/claude-accounts.md`, the package docs and `pattern/PATTERN-config-layers.md` describe the new cell.

## Design decisions

- `shuttleengine.HeldAccount` gains `Letters`, the hub letters that map to the row's number now, in alphabetical order.
  They follow the hub's letters and the machine's map as they stand, so they may lack the letter the pick recorded.
  The cell shows the first one.
- `claudeengine.HeldAccount` computes `Letters` through the new `lettersNow`.
  While the hub sets no list of letters, the hub's letters follow the machine's registry, so `lettersNow` reads it.
  That read can seed the registry on a machine that holds none, so the `HeldAccount` contract now says it writes no row
  but may write that one-time seed.
- `HeldAccount` now also fails when `claude.yaml` does not read, where before only the account file could fail.

## To check

- `pattern/PATTERN-config-layers.md`: its bullet on the account each task shows now says `hubgeom.ListedAccounts` reads it
  from the worktree row and the current hub letters, with no setting lookup.
  Check that the bullet matches `hubgeom.ListedAccounts`.
- Run `lym board list --text` and render the board on a hub with a running task on an inherited account,
  a task on a number no hub letter maps to, and a task with no row.
  The tests cover the cell text and the listing, but the views were not run by hand.

## Merge danger

**Door:** two-way
**Blast radius:** shuttleengine
