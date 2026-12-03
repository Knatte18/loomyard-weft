---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/dobbyreads.go:902
    summary: A saved listing record with no written_at stamp, as an older dobby binary writes, makes the -vv Debug line report written_at 0001-01-01 and an age of about 292 years instead of saying the record carries no write time.
    fix: "In DobbyViewReader.Read, inside the `if saved != nil` branch, keep runsFrom = dobbyengine.RunsFromSaved and listedAt = saved.WrittenAt, but when saved.WrittenAt.IsZero() log the Debug line with only the dobby key and a message saying the runs are drawn from the saved listing record, which carries no write time; log the written_at and age keys only when WrittenAt is set. The view fields stay as they are."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:40
    summary: The Merge danger section calls the door two-way while the diff changes the dobby listing record's format, adding written_at, a record that a lym binary of another version reads (a running dobby writes it, lym beam status and the batten overview read it).
    fix: "In _lym/landing/summary.md, change the line `**Door:** two-way` to `**Door:** one-way`, the listing record format change being the reason; leave the Blast radius line as `beam`."
---

The diff makes every change the board entry asks for.
`lym beam status -vv` now logs at Debug whether each dobby's runs were drawn from the saved listing record or built from the run files, with the record's age.
The view's JSON carries `runs_from` and `runs_listed_at` too.
`--build-listing` forces a fresh build through `DobbyViewReader.IgnoreSavedListing`, and the default path is unchanged when the flag is absent.
Both review rubrics gain a rule requiring evidence that a measurement reaches the changed path, and no existing rule is dropped or weakened.
The move of `beam status` into `status.go` is byte-identical apart from the file header and imports.
`cli.go` drops to 905 lines, so removing its ratchet entry follows PATTERN-file-length.
The tests add assertions to existing broad tests and loosen nothing.

### [LOW] An unstamped saved record logs a nonsense age

**Location:** internal/battencli/dobbyreads.go:902

**Issue:** `now.Sub(time.Time{})` saturates at the maximum duration.
A dobby still running a binary from before this change writes records without `written_at`, and it rewrites them only when its listing changes.
Until it restarts, `-vv` reports such a record as written at year 1 and about 292 years old, when it should say the record carries no stamp.
The view itself is right: `runs_from` is `saved` and `runs_listed_at` is omitted.

### [LOW] The door is called two-way while the listing record's format changes

**Location:** _lym/landing/summary.md:40

**Issue:** The rubric makes a `two-way` call a finding when the diff changes a record format another binary reads.
`dobbyengine.Listing` gains `written_at`, and binaries of different versions write and read the record across an upgrade.
The added key is tolerant both ways, so the practical risk is small, which is why this is LOW.

## Rejected

- `docs/research/hub-services-cpu-profile.md:107` describes `lym beam status -vv` as listing the runs the way a dobby tick does. It is a dated measurement report, exempt from staleness, and the diff changes neither the report nor the case it measured.
- No test of the `--build-listing` flag wiring or of the Debug line: neither guards against wrong code landing, data loss or a corrupted record, so a missing test is no finding under the test-economy rule.
