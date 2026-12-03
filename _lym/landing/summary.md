# beam status names a dobby's listing source and can build the listing

`lym beam status` draws a live dobby's runs from the listing record the dobby saved, and reads no run file.
Nothing in its output said so, so a timing of `lym beam status -vv` taken as the cost of one run listing measured a record read instead.
This change makes the source visible and adds a way to force a freshly built listing.

## What changes

- **The dobby view names its listing source.**
  `dobbyengine.View` gains `runs_from`, `"saved"` when the runs were drawn from a live dobby's listing record and `"built"` when they were listed from the run files,
  and `runs_listed_at`, when the dobby wrote that record.
  `DobbyViewReader.Read` fills both and logs the same at Debug with the record's age, so `lym beam status -vv` prints it on stderr.
- **The listing record carries its write time.**
  `dobbyengine.Listing` gains `written_at`, stamped with the time of the scheduling tick that wrote it.
  The dobby still writes the record only when the listing changed, so the stamp is the time of the last change, not of the last tick.
- **`lym beam status --build-listing`** lists every dobby's runs from the run files, the live ones included, through the new `DobbyViewReader.IgnoreSavedListing`.
  It is the read to time or debug the run listing by.
- **Review rubrics.**
  The Discussion-Review rubric flags a Decision or acceptance criterion that names a command to measure a changed path without naming evidence that the command reaches it.
  The Code-Review rubric flags a figure offered as evidence about changed code with no sign its command reached that code, or whose command read a cached or saved record instead.
- **`beam status` moves to `internal/beamcli/status.go`.**
  `cli.go` drops under the 1000-line cap, so its file-length ratchet entry goes.

## Design decisions

- The source is a field of the view rather than only a log line, so the JSON envelope a script or agent reads carries it without `-vv`.
  `runs_from` is omitted when a view's builder does not set it, so views built in tests are unchanged.
- The age is derived at read time from `written_at`, never stored, so it stays true however long ago the record was written.
- A record without `written_at` still reads as current when its process stamp matches; its `runs_listed_at` is then zero.

## Tests

- `TestDobbyViewReader_DrawsALiveDobbysRunsFromItsListing` asserts `runs_from` and `runs_listed_at` on every read:
  `saved` with the record's write time for a live dobby's own record, `built` with the zero time for every fallback,
  and `built` for a reader told to ignore the record while the dobby is live.
- `TestDrivePasses_RecordsTheListingItRead` asserts the record's `written_at` equals the writing tick's time.

## Merge danger

**Door:** two-way
**Blast radius:** beam
