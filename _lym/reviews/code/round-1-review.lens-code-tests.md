```yaml
lens: code-tests
outcome: reported
```

My task was the code-tests lens: for each critical behaviour the diff adds or fixes, find the test that would fail if it broke.

**Critical behaviours and the tests that pin them**
- **Saved or built source in the view.** The view says `saved` and gives the record's write time for a live dobby's own record. It says `built` with a zero time for every read from the run files: a dobby that is not live, a record another process wrote, or one with other start ticks. Pinned by `TestDobbyViewReader_DrawsALiveDobbysRunsFromItsListing`.
  - Evidence: `internal/battencli/dobbyruns_integration_test.go:426-428`, where the `readSlugs` closure asserts `built` and a zero time on every read from the run files, and `:463-465`, which asserts `saved` and `writtenAt`.
- **Forced build.** A reader told to ignore the saved record lists a live dobby's runs from the run files and marks them `built`. Pinned by the same test.
  - Evidence: `internal/battencli/dobbyruns_integration_test.go:467-470`. `readSlugs` uses the `reader` variable itself, so the new reader made at `:471` is the one later reads use, and the reads after it go back to the default path.
- **Write time stamped on the record.** The dobby stamps `written_at` with the time of the tick that wrote it. Pinned by `TestDrivePasses_RecordsTheListingItRead`.
  - Evidence: `internal/dobbyengine/passes_test.go:577-579`.
- **`--build-listing` reaching `IgnoreSavedListing`, and the `-vv` Debug line with the record's age.** No test covers either. Neither is critical: a break in either lands no wrong code, loses no data and corrupts no record or run state. Under the lens this is no finding.

**Economy and loosened checks**
- The diff adds no new test function. Every new check is an assertion added to an existing broad test, so there is nothing to merge.
- The one changed assertion, `internal/beamcli/dobbydeps_integration_test.go:660`, only passes the new `false` argument. Nothing was loosened, and `TestDobbyStatus_ShowsTheIdentityRefusal` still checks what its name says.

**Findings:** none.

Tool calls:
1. `sed -n 414,480p internal/battencli/dobbyruns_integration_test.go`: my context had only the diff hunks of this test. I needed the whole `readSlugs` closure to confirm that the forced-build read asserts `built` and that the reassigned `reader` is the one later reads use.

I created no throwaway repositories.
