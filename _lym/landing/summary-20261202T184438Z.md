# Set the tasks' account apart from the orch's; show each task's account

## What changes

A project or beam can now put its own orch on one Claude account and the tasks below it on another, each with one setting.
Every board view now shows the account a task uses, including the letter an `auto` task's latest session took.

- `beam.task_account` joins the per-task beam settings (`internal/beamsetting`).
  It takes what `beam.account` takes, or `""`, the template value, which leaves the tasks on `beam.account`.
  Only the prime's or a beam's `beam.yaml` sets it.
  A board entry's `run_settings` and a run profile that carry it are refused, and the refusal names the `beam.yaml` that sets it.
  Like the other per-task keys, the hub's default `beam.yaml` does not take it.
- `dobbyengine` gains `LookupTaskAccount` and `LookupOrchAccount`, and `LookupAccount` picks one of them by the chain's head:
  - A task's account is its worktree's pin on this machine, carried in the chain's new `Pin` field.
    Failing a pin it is, nearest place first, a board entry's `account` field, or a beam's or the prime's `task_account`, else that place's `account`.
  - An orch's account, the prime's or a beam's, is its own `account`, else the nearest place above's.
    `task_account` never reaches an orch.
  - `LookupWithSource` answers `beam.account` through the same walk, and answers `beam.task_account` as the account of the tasks at the head.
- A task worktree's row in the Claude account file carries a pin marker, `pinned`.
  - `lym claude account set <letter>` in a task worktree writes the pin, and `lym claude account set auto` clears it.
  - At launch, a pinned row passes its pin to the hub's lookup, so the pin wins over every place.
  - A row without the marker records only the account the latest launch took.
    That row is read for display, and to keep an `auto` row's account while it stays usable.
  - `shuttleengine.Worktree.Account` now takes the pin, and `HeldAccount` reports `Pinned`.
  - `lym claude account show` marks a pinned row.
- The board's account cell is shared by the README's Account column, `board.html` and `lym board list --text`.
  It shows the resolved setting, and for an `auto` task with a row on the rendering machine the letter its latest session took, such as `auto → B`.
  A task set to a letter shows the letter, and one with no row there shows its setting alone.
  - `hubgeom.ListedAccounts` resolves the cell for each entry, and both `hubgeom.BeamModes` and the listing call it.
  - `board.html` shows the account in each entry's head, from a new `account` field in `board-data.js`.
  - The README's Settings table gains a Tasks' account column beside Account, each with the place that set it.
- `pattern/PATTERN-config-layers.md`'s per-task section lists `beam.task_account`, describes the two settings, the pin, and the letter values.
  `docs/reference/claude-accounts.md` describes the same.

## Design decisions

- The pin enters the lookup as a field of the chain the caller builds, not as a read inside `dobbyengine`.
  The pin lives in the Claude engine's machine-local file, and the lookup reads no engine state.
  This keeps one lookup deciding the account: the launch, the board cells and `account show` all pass the pin in.
- A task's own worktree no longer keeps the account it took when it was made.
  Each launch resolves the setting up the chain, so a later change of a beam's `task_account` reaches the task's next session.
  Only a pin holds a task to one letter.
- The page that `lym board open` serves live builds its view with no settings read.
  It shows each entry's own `account` field; the rendered `board.html` and `board-data.js` show the resolved account.
  Reading every entry's chain and row on each live request would make every page load as slow as a render.

## Merge danger

**Door:** one-way
**Blast radius:** accounts

Rows that an earlier build wrote carry no pin marker, so they read as no pin.
A task moved with `lym claude account set <letter>` before this change returns to its chain's account at its next launch.
To keep such a task on its letter, run `lym claude account set <letter>` again in its worktree.
A `task_account` that an operator writes to a `beam.yaml` is read by every machine of the hub.
A build from before this change takes no account of it, so its tasks run on `beam.account` there.
A revert of the landing commit leaves the written values in place.
A mistake shows as a session launched on the wrong account, through the launch path in `claudeengine`, the lookup in `dobbyengine` and the board cells.
