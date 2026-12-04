```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 change set (`farmkit.AptRecordingsDir` and its readers).

**Findings**

1. **LOW**
   - **Changed text:** the new export `AptRecordingsDir` in `internal/testkit/farmkit/apt.go`, and its new reader `TestAptReaders` in `internal/farmserve/provision_test.go`.
   - **Summary:** the `apt.go` file header and the `farmkit` package doc still say the kit hands tests only the apt-get stand-in. It now also hands out the recordings directory, to tests that use no stand-in.
   - **Evidence:** the `apt.go` header reads "apt.go hands tests a stand-in for apt-get that answers with apt-get's recordings. A farm server under test installs packages with it." The package doc in `farmkit.go` reads "The kit also hands tests the recordings of the files the server's start probes read, and a stand-in for apt-get that answers with apt-get's recordings." `TestAptReaders` and `recordedAnswer` now call `farmkit.AptRecordingsDir(t)` to read the answers directly.

Everything else I checked agrees with the change:
- The search found no remaining `aptRecordings` or second `aptRecordingsDir` declaration, and no second Go literal of the apt-get recordings path.
- `testdata/apt-get/SOURCES.md` names no constant or file the change moved, and its "Each answer directory holds `stdout`, `stderr` and `exit`" matches the new doc comment and the directory listing.
- The change description in `_lym/landing/summary.md` still holds.

Outside this change set: `testdata/dpkg/neve-status` is also declared twice (`dpkgRecording` and `dpkgStatusRecording`). The fix did not touch or worsen it, so it is not a finding.

I created no throwaway repositories.

**Tool calls**
1. `grep` for the recordings path and identifiers, `cat _lym/landing/summary.md`, `ls` of the recordings: my context had no repo-wide search after the edit, no change description and no directory listing.
2. `cat internal/farmserve/testdata/apt-get/SOURCES.md`: my context did not show it.
