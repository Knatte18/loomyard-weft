# kwinplace: send script reports over the session bus, not the journal

Window placement and `lym reed retile` never placed windows into tiles for a user whose messages journald files in the system journal.
`internal/kwinplace` read its KWin script's marker lines only from the user journal of `plasma-kwin_wayland.service`.
journald files the messages of a UID it counts as a container's, such as an AD/SSSD domain UID, in the system journal.
That user cannot read the system journal, so every script run waited for an end marker that never came and timed out.

Each script run now has a second channel back that does not go through the journal.
A run also fails at once with a named cause when the user journal is unreadable and no second channel is open.

Closes #445

## What changes

- `internal/kwinplace/busreport.go` is new.
  The running process opens a private session-bus connection per script run and exports one method on it, `org.loomyard.KWinPlace.Report`.
  It never starts a bus.
  The wait for the connection is bounded by the per-call timeout.
- Each script (`query.js`, `apply.js`, `arm.js`) still logs every marker line to the journal.
  It also collects the lines, and with the `end` line it calls the method over the bus with the whole report as one newline-joined string.
  The script learns the destination (the connection's unique name), path, interface and method through a new `report` object in its JSON input.
  A zero `ReportTarget` leaves `destination` empty, and the script then reports to the journal alone.
- `readReport` polls both channels on every pass, and the first that holds the end marker ends the wait.
  It stops reading the journal for the rest of a run once `journalctl` fails or reports the journal unreadable while a bus channel is open.
- `execLogged` and the `Runner.exec` hook now also return standard error, so `journalctl`'s complaint can be read.
- `github.com/godbus/dbus/v5` v5.2.4 is a new dependency.
  `go.sum` also drops the older `tenter` v0.2.0 hashes, which nothing requires.

## Design decisions

- The journal read stays when the bus connection or export fails, so machines where the journal works today behave as before.
  The failure to open the bus is logged as a warning.
- An unreadable user journal is recognised by `journalctl --user` writing `No journal files were opened due to insufficient permissions` to standard error.
  - With no bus channel, the run fails at once with the new `ErrJournalUnreadable`, which carries `journalctl`'s own text and why the bus channel is missing.
  - With a bus channel, the journal is dropped from that run's wait and the run waits on the bus.
    If the report then never arrives, the error joins `ErrScriptTimeout` with `ErrJournalUnreadable`, so the timeout names its cause.
- The method receives the whole report once, with the end marker, rather than line by line, so one call carries a run's report and the end marker can never arrive ahead of earlier lines.
- Lines from the bus and from the journal are parsed by the same `ReportLines`.

## Tests

- `runner_test.go` covers four cases:
  - an unreadable journal with the report on the bus;
  - a journal-only report ending a run that has a bus channel;
  - no report on the bus with an unreadable journal, which times out naming the journal;
  - an unreadable journal with no bus channel, which fails at once after one journal read.
- `scripts_test.go` pins the `report` object in the apply script's input with a target and in the arm script's input with none.
  `runner_test.go` pins the query script's target.
- A recording of the `journalctl` standard error from issue #445 is added under `testdata/recordings/domain-user-journal`.

## To check by hand

- The session-bus back channel has not been run against a real KWin on a machine whose user has no readable journal.
  The only test that does is `TestContract_TheRealKWinAnswersAsRecorded`, which now leaves the journal unread so the query report must arrive over the bus.
  Run it where KWin runs: `lym gate test --tier 3 ./internal/kwinplace -- -run TestContract_TheRealKWinAnswersAsRecorded`.
  The journal read remains for machines where the bus channel fails.

## Merge danger

**Door:** two-way
**Blast radius:** kwinplace
