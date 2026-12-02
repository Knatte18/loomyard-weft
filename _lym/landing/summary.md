# Every board view shows the account a running task runs on, as `A [1]`

The board views used to show a task's account setting, such as `auto → B` or `account B (inherited)`.
That told which setting a task follows, not which account its sessions use,
and the letter shown was the one recorded at launch, which goes stale once the hub's letters or the machine's map change.
Now every view shows, for each running task, only the account its sessions run on.

## What changes

- The README's Account column, each entry's head in `board.html` and `lym board list --text` show, for each task whose worktree holds a row on the rendering machine,
  the account number that row names with the hub letter that maps to it now: `A [1]`, or `[1]` when no hub letter maps to the number.
  The listing prints it as `account A [1]`.
- A task with no row on the machine, a note, a project and the root show no account.
  No view shows an entry's own `account` field, the resolved setting, `(inherited)`, the beam-not-on-this-machine cell, or the letter the row recorded at its pick.
  `lym claude account show` in the worktree still prints the setting and the recorded letter.
- `shuttleengine.HeldAccount` gains `Letters`: the hub letters that map to the row's account number now, in alphabetical order.
  The Claude engine computes them from the hub's `claude.account_letters` and the machine's `claude.account_numbers`,
  and reads the machine's account registry only while the hub sets no list of letters.
- `boardengine.ListedAccount` is now a number, a letter and an unread flag.
  `hubgeom.ListedAccounts` takes task slugs and reads each worktree's row, so it no longer walks the board's project chain;
  `hubgeom.ListedEntry` is gone, and the `list --text` account read no longer reads the board.
- The package docs of `boardengine`, `boardcli`, `hubgeom` and `claudeengine`, and `docs/reference/claude-accounts.md`, describe the new cell.

## Design decisions

- The cell takes the first hub letter that maps to the number, in alphabetical order, the same letter an `auto` pick records for that number.
- The README's Settings table still shows each place's `beam.account` and `beam.task_account`,
  and an open plain project's facts line still names its own `account` field.
  Those describe a place's configuration rather than a task's account, and are the only views of it on the board.
- A failed row read still shows `not read`, so a broken account file is visible rather than looking like an idle task.

## Tests

- `TestClaude_HeldAccount_NamesTheHubLettersOfItsNumberNow` pins the letters for a number the hub's list remaps, one the machine's map gives two letters, one no letter maps to, and the registered-numbers case with no hub list.
- `TestListedAccount_Text` pins `A [1]`, `[3]` and `not read`.
- `TestRenderToDisk_ShowsTheAccounts` pins the README and `board-data.js` cells and that an entry's own account field and setting no longer show.
- `TestListedAccountCells` drives the listing over a hub with a letter list: a remapped row, a pinned row, a number with no letter, a task with no row, a note and the root.

## To check by hand

- On a real hub, render the board with a running task and confirm `board.html` shows `account A [1]` in the entry's head.

## Merge danger

**Door:** two-way
**Blast radius:** board
