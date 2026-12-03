# beam status: name the source of a dobby's runs and build on request

With a live dobby, `lym beam status` draws that dobby's runs from the listing record it saved and reads no run.
Nothing in the output or the log said so, and no flag forced a build,
so timing run listing through `lym beam status -vv` could measure nothing about the code under test.

Closes #386

## What changes

- Each dobby view in `lym beam status` carries `runs_from`:
  `saved` when the runs were drawn from a live dobby's listing record, `built` when they were listed from the run files.
- A view drawn from the record also carries `runs_listed_at`, the time the dobby wrote it.
  Each read logs the source at Debug, with that time and the record's age, so `-vv` shows it.
- `lym beam status --build-listing` lists every dobby's runs from the run files, live dobby or not.
  This is the read to time or debug run listing by.
- The dobby stamps its listing record with the tick's time, in a new `written_at` field.
- The Discussion review rubric now makes it a finding when a Decision or acceptance criterion names a command
  to measure a changed path without naming the evidence that the command reaches that path.
  The code review rubric makes it a finding when a figure offered as evidence about changed code,
  in the change description or a commit message, carries no sign that its command reached that code,
  or came from a command that took another path.
- `lym beam status` moves from `internal/beamcli/cli.go` to `internal/beamcli/status.go`,
  which takes `cli.go` out of the file-length ratchet.
  The verb's long help is shortened, and the detail it drops is in the `internal/beamcli` package doc.

## Design decisions

- The dobby writes the listing record only when the listing changed.
  An old `runs_listed_at`, and so a large logged age, can still describe the current runs.
- A record with no `written_at` is still drawn from.
  Its view says `saved` without `runs_listed_at`, and the Debug line gives no write time or age.
- Forcing a build is an option on `DobbyViewReader` (`IgnoreSavedListing`);
  a reader that does not set it keeps drawing from a live dobby's record.
  `--build-listing` leaves the record itself untouched.

## Merge danger

**Door:** two-way
**Blast radius:** hub
