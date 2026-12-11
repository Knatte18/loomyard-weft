# Send KWin script reports over the session bus, journal as fallback

Window placement and the retile never placed a window for a user who has no readable user journal.
`internal/kwinplace` read every KWin script's marker lines only through `journalctl --user -u plasma-kwin_wayland.service`.
journald files the messages of a user whose UID it counts as a container's in the system journal.
SSSD/AD ID mapping hands out such UIDs (issue #445: UID 1856216086, inside systemd's default container range 0x00080000..0x6FFFFFFF).
Such a user cannot read that journal, so no script report ever arrived, and every run timed out or failed with no stated cause.

## What changes

- **A back channel on the session bus.**
  For each script run the runner opens a private session-bus connection (`github.com/godbus/dbus/v5`, a new dependency).
  It exports `org.loomyard.KWinPlace.Report(s)` at `/org/loomyard/KWinPlace` on that connection (`busreport.go`).
  The connection's unique name, path, interface and method go into the script's input as `report`.
  Each script (`query.js`, `apply.js`, `arm.js`) still logs every line to the journal.
  With its `end` line it also sends the whole report in one `callDBus` call to that target.
  Sending the report in one call keeps its lines in order, whatever order the bus would deliver several calls in.
- **Either channel ends the wait.**
  `readReport` polls the bus inbox and the journal, and takes the first that holds the run's end marker.
  On a machine where the journal works today, a report that never comes over the bus still arrives through the journal.
  With a bus channel up, a journal read that fails, or a journal the user may not read, stops the journal reads for that run, and the run waits on the bus alone.
- **The journal alone when the bus is unavailable.**
  When the connection cannot be opened, the run is logged as reading the journal alone, as before.
  The connection never starts a bus: an absent session bus fails the open, and the run falls back to the journal.
  A journalctl whose standard error says `No journal files were opened due to insufficient permissions` then fails the run at once with `ErrJournalUnreadable`.
  The error carries journalctl's message and why the bus channel failed, so the timeout no longer hides the cause.
- The runner's exec seam now returns standard error too, since journalctl may print that message whether it exits 0 or not.

## Design decisions

- The journal stays as a fallback instead of being replaced.
  The bus path can be proven against a live Plasma session only by the hand-run contract test.
  Keeping the journal limits the risk on machines where it works today.
- Each run uses its own connection, addressed by its unique name, instead of a well-known name.
  No name can then be held by a stale process, and runs need not coordinate any name between them.
- `journalctl` stays among the pre-launch checks, since it is still the fallback channel.

## Tests

- `TestRunner_ScriptRuns` gains three cases:
  - A run whose journal answers the recorded permission error and whose bus channel holds the recorded report succeeds from the bus, and the script carries the report target.
  - A run with a bus channel that stays empty still ends from the journal.
  - A run with no bus channel and the unreadable journal fails at once with `ErrJournalUnreadable`, after one journal read.
- The journalctl message is a new recording, `testdata/recordings/domain-user-journal`, quoted from issue #445.
- `TestContract_TheRealKWinAnswersAsRecorded` now refuses every journal read, so its query report must come over the session bus.
  It needs a Plasma 6 Wayland desktop and is run by hand; its doc comment holds the command.
  It is the one check that the real KWin's `callDBus` reaches the exported method, and it has not been run against a live session for this change.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
