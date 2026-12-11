# reed: action row on its own bar line, one autonomy button per level

Reed's status bar had grown crowded:
its third line held the follow button, the slack toggle, the RC button, the away toggle,
the autonomy toggle and then the whole action row.
The autonomy toggle stepped `beam.autonomy` off, halts, full and back to off,
so reaching a level could take two clicks and pass through a level nobody wanted.

## What changes

- The bar grows from three lines to four.
  Line 3 holds the follow button, the toggles and the autonomy buttons;
  line 4 holds the action row alone, so a long row no longer crowds the toggles off the bar.
  `statusFormats` in `internal/reedengine/windowsize.go` lists the lines,
  and both the `status-format[i]` pins and each session's `status` count derive from it.
- In a prime's or a beam's session the single `auto off|halts|full` toggle becomes the label `auto`
  followed by three buttons, `off`, `halts` and `full`.
  Only the current level's button is lit: `off` white, `halts` green and `full` red.
- A click on a button sets that level at once.
  The hidden verb `lym beam autonomy-step` is replaced by `lym beam autonomy-set <button>`.
  Reed's click line was the only caller of `autonomy-step`, and no reference to it remains.
  The new verb takes the clicked range name (`autonomy-off`, `autonomy-halts` or `autonomy-full`) and writes
  through `lym config beam --set autonomy=<level>` as before.
  A click on the level already in force writes nothing.
  An unknown button word is reported on the clicking client's bar.
- `docs/overview.md` and the package docs of `beamcli`, `reedcli` and `reedengine` describe the autonomy buttons;
  the file comment of `internal/reedengine/bar.go` describes the fourth line.

## Design decisions

- Each button is its own tmux user range, named by its word.
  The click binding matches any range starting `autonomy-` and passes `#{q:mouse_status_range}` to the verb,
  so one pinned click line serves all three buttons.
- The verb's per-worktree lock is renamed `autonomy-set.lock`.
  It still spans the read and the write, so two quick clicks never interleave their write and read-back.
- tmux status formats are server-wide, but each session draws only as many lines as its own `status` option says.
  A session pinned by an older build would keep `status 3` and never show line 4.
  So the stale-build re-pin (`repinStaleBindingsLocked`) now also calls `repinSessionLineCountsLocked`,
  which sets every listed session whose `status` is a number other than the new count to that count.
  A session whose `status` is `on` or `off` is left alone, since no reed build gave it a multi-line bar.
- The four `internal/testkit/tmuxrec` session recordings were captured again from real tmux 3.6
  for the new format strings and the fourth `status-format` pin.

## Check by hand

- On a running hub, deploy the new binary and run any reed op:
  confirm an existing prime or beam session goes from three bar lines to four without a restart,
  with the toggles and autonomy buttons on line 3 and the action row on line 4.
- Click each of `off`, `halts` and `full`:
  the clicked button lights at once, the bar shows the new level,
  and a click on the lit button leaves `beam.autonomy` unchanged.
- In a task's session, confirm no `auto` label or autonomy buttons are drawn.
- Until the re-pin runs, a server still holds the old click line, which runs the removed `autonomy-step` verb;
  a click then does nothing visible, since the click line discards the verb's output.
  Confirm the first reed op after the deploy re-pins the bar and the click line before the buttons are used.

## Merge danger

**Door:** two-way
**Blast radius:** reed
