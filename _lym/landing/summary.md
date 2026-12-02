# Add beam.task_account and show the account each task uses on the board

A project or beam can now put its own orch and its tasks on different Claude accounts, and the board shows which account each task runs under.

## What changes

- `beam.task_account` is a new per-task beam setting, `""`, `auto` or a hub letter.
  It is set only in the prime's or a beam's `beam.yaml`.
  A board entry's or run profile's `run_settings` that carry it are refused, and so is a plain project's entry.
  A plain project's `account` field keeps meaning the account of the tasks under it.
- `dobbyengine` keeps one lookup and splits it in two walks over the same chain.
  - `LookupTaskAccount` gives a task its worktree's pin, else its entry's `account`, else the nearest place's `beam.task_account`, else the nearest `beam.account`, else the template's.
  - `LookupOrchAccount` gives the prime's or a beam's orch its own `beam.account`, else the nearest place above's.
    `beam.task_account` never reaches an orch.
  - `LookupAccount` picks between them by whether the chain's head is a board entry.
  - An absent beam still stops either walk with `AccountBeamAbsentError`.
- A pin is a new `pinned` marker on a task worktree's row in the account file.
  `lym claude account set <letter>` run in a task worktree writes it, and `set auto` clears it and resolves the setting up the hub again.
  A row without the marker is read only for display and to keep an auto pick's account.
  A row an older build wrote by `set <letter>` therefore no longer pins: the task follows the hub's setting from its next launch.
  `account show` prints the setting a task follows and where it is set, and marks a pinned row.
  The refusal for a letter the machine does not register names the ways off it, the pin included.
- The README's account column, a new account line on each entry in `board.html`, and `lym board list --text` show the resolved setting.
  A task with a row on the rendering machine shows the letter its latest session took, as `auto → B`.
  A task with no row there shows the setting alone, and a task set to a letter shows the letter.
  The listing's old `, runs on <number>` suffix is gone.
- `hubgeom.ListedAccounts` is the one place that resolves each entry's account for these three surfaces.
  `hubgeom.BeamModes` carries the per-entry accounts and `beam.task_account` with the beam settings, and the board's Settings table shows `task_account` and the place that set it.
- `pattern/PATTERN-config-layers.md`'s per-task section lists `beam.task_account` and describes the two account settings, the pin and the letters.
  `docs/reference/claude-accounts.md`, the `template.yaml` comments and the `lym claude` help carry the same.

## Design decisions

- The pin lives in the machine-local account file, not in the board or a `beam.yaml`, so a pin never leaves the machine whose row holds it.
  The field is `omitempty` JSON read through the tolerant record reader, so an older build ignores it.
- `beam.task_account` stays out of the hub's default `beam.yaml`, as `beam.account` does.
- The board cells fall back to the entry's own `account` when the render holds no resolved account for it, such as a board that did not read.

## To check by hand

- The live board page's per-entry account line (`board.html` with `hubgeom.readEntryAccounts`) is not verified by a test against a running board.
  Check that it reads right for a task with no row, a pinned task and an entry whose account does not resolve.
- Run `lym claude account set <letter>` and then `set auto` in a task worktree on a real machine, and confirm `lym claude account show` and `lym board list --text` follow.

## Merge danger

**Door:** two-way
**Blast radius:** account
