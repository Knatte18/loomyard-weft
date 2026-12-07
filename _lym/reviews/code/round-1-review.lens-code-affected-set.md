```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I checked what the diff's changes force outside the lines it touches. Of the four changes that reach beyond their own lines, two leave something wrong: a log parser that reads the crashed build as the call's failure, and docs that still say the build is not rerun.

**Per change, the set found:**
- **`runBuild` reruns a crashed build, writing a second build summary line and record.** These are the parts that read or describe it:
  - `gateslot.FailedTier` (`internal/gateslot/runlog.go:999-1023`) and its callers (`internal/landingshed/verifygate.go:124`, `:584`; `internal/landingshed/fixerrun.go:117`): not covered, finding 1.
  - `internal/gatecli/doc.go:96`: not covered, finding 2.
  - `internal/gatecli/doc.go:286-291`: covered.
  - `docs/dotnet-hub.md:68` and `docs/overview.md:1214-1215` ("runs once per call"): not covered, finding 3.
  - The build-record count in `report.go:254`: covered, since it counts both builds as build runs.
  - `detachwait.go` `callHost` and `ranEveryListedTier`: covered, since they skip build records.
  - `buildFailedRun` reading a log that opens with the preface line: covered, since it keeps only the log's last lines.
  - The live tests asserting `len(builds) == 1` (`test_integration_test.go:989`, `:1116`, `:1611`; `scopes_integration_test.go:705`): covered, since none of them crashes.
- **Build records now carry `Rerun`.** The field's doc at `internal/gateslot/runlog.go:150-153` ("the record of a tier's one rerun") was left unchanged: finding 4. The record's readers in `run.go:797` take tier results only, so they are covered.
- **`noTestRanReason` names the crash signal.** It is read by red-first's error envelope, the new unit row and the .NET integration test's new check: covered.
- **`crashSignalOf` is extracted out of `tierrun.go`.** Its callers are `runnerCrash` and `build.go`, and the file-length ratchet entry for `tierrun.go` (1064) matches `wc -l`: covered.
- **Commit messages:** the `Root-Cause:` trailer is present and no `Pattern-Departure:` trailer is used. No `PATTERN.md` changes are declared.

**Findings:**

1. **BLOCKING, design.** Location: `internal/gatecli/build.go:136-137` (`runBuildOnce` prints `BuildSummaryLine` for the crashed first attempt).
   - The gate's output now holds `gate test: build before tierN … exit 134` even when the rerun passed.
   - `gateslot.FailedTier` returns the first non-zero summary line, so if a later tier then fails on its tests, it names the build.
   - As a result, `verifygate.writeFailure` writes a landing failure record with `Build: true` and no failing tests (`internal/landingshed/verifygate.go:124-127`). The pr-review halt also says "the pr-review gate build failed" (`verifygate.go:584-587`).
   - Tier reruns avoid this because the first attempt's record is written by `writeRecord` alone, with no summary line (`tierrun.go:704`).
   - Evidence: `internal/gateslot/runlog.go:999-1023`, `internal/landingshed/verifygate.go:124-127` and `:584-587`.

2. **MEDIUM, consistency.** Location: `internal/gatecli/doc.go:96`. The package doc still says "The build step is not rerun.", which the diff makes false; the rerun is described only at `doc.go:289-290`. Evidence: `internal/gatecli/doc.go:95-96`.

3. **LOW, consistency.** Location: `docs/dotnet-hub.md:68` and `docs/overview.md:1214`. Both say the hub's build "runs once per call" on this machine, with no mention of the crash rerun. The diff updated `build.go`'s header and `doc.go` but left these. Evidence: the grep output for `docs/dotnet-hub.md:68` and `docs/overview.md:1214-1215`.

4. **LOW, consistency.** Location: `internal/gateslot/runlog.go:150-153`. The `Rerun` field's doc says it is set on "the record of a tier's one rerun" after "a runner crash, a resource shortage or a stop for a memory limit". Build records now carry it after a build crash, which the doc leaves out. Evidence: `internal/gateslot/runlog.go:150-154`.

I created no throwaway repository.

Tool calls:
- `wc -l` on `tierrun.go` and `build.go`, plus a grep for `Rerun` and "rerun" in `gateslot`, `gatecli/doc.go` and `docs/`: to check the file-length ratchet value and the docs that describe the rerun, which the manifest lacked.
- `sed` on `doc.go:75-97` and `:755-766`, plus a grep for `buildRecords` asserts: to read the doc passages describing reruns and the tests that count build records, which my context lacked.
