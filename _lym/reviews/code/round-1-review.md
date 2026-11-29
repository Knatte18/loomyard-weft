---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/buildcache/buildcache.go:63
    summary: The trims table keys the go row on a bare "go" scoper literal, adding one more repeat of a scoper name that gateslot validates as literals too, so a scoper rename makes Trim skip silently
    fix: "In internal/gateslot/config.go declare the scoper names once as exported constants (for example `ScoperGo = \"go\"`, `ScoperNone = \"none\"`, `ScoperDotnet = \"dotnet\"`, each with a doc comment) and use them in `scoperRedFirstMode` (config.go:73) and in the validation at config.go:338. In internal/buildcache/buildcache.go import internal/gateslot and key the go row as `gateslot.ScoperGo` in `trims`. Also replace the `cfg.Scoper == \"go\"` literal at internal/gatecli/tiers.go:196, which the affected-set lens found and this handler read. Importing gateslot from buildcache makes no cycle: gateslot does not import buildcache, and only cleanupcli imports both."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: "_lym/landing/summary.md#Merge danger"
    summary: The blast radius `cleanup` names less than the diff can break, because every gate run's record write now deletes logs, and the trim deletes entries from the Go build cache that every Go build on the machine shares
    fix: "In _lym/landing/summary.md, in the `## Merge danger` section, change the `**Blast radius:**` line to `**Blast radius:** machine`. In the prose below it, add one sentence saying that every gate run's record write applies the log bound, and that the trim acts on the machine-wide GOCACHE that every Go build of every project on the host shares."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/buildcache/buildcache_integration_test.go:41
    summary: The Skipped report for a host with no go command on PATH has no test, so a broken exec.ErrNotFound branch would fail every non-Go host's cleanup unnoticed
    fix: "In TestTrim (internal/buildcache/buildcache_integration_test.go), which is already serial because it uses t.Setenv, add a subtest `HostWithoutTheGoCommandIsSkipped`. It calls `t.Setenv(\"PATH\", t.TempDir())`, then `buildcache.Trim(t.Context(), \"go\", now, true)`. It asserts err == nil, report.Skipped != \"\", report.Dir == \"\" and report.RemovedFiles == 0, and that the seeded `old` entry still exists. Run that subtest after `GoScoperTrimsTheCacheTheGoCommandNames`, or seed its own entry, since that subtest removes `old`."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/runlog.go:306
    summary: An apply whose removals fail still returns every doomed path, so lym cleanup's logs segment lists files under removed that are still on disk, and no test covers the sweep's failure paths
    fix: "In sweepRunLog (internal/gateslot/runlog.go), on apply, build the returned list from the paths whose os.Remove succeeded or returned os.ErrNotExist, leaving out the failed ones, and keep returning errors.Join of the failures. Update SweepRunLog's doc to say a dry run lists what an apply would remove, and an apply returns what it removed. In TestSweepRunLog (internal/gateslot/runlog_test.go) add a case that seeds a doomed log, makes the directory read-only with `permkit.Chmod(t, dir, 0o555)` (internal/testkit/permkit), and runs sweepRunLog with apply true. It asserts a non-nil error, that the doomed path is absent from the returned list, and that the file still exists."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/buildcache/buildcache.go:100
    summary: When go env GOCACHE prints `off` the cache is disabled, yet the go row treats `off` as a path and fails every cleanup with a way forward telling the operator to re-point GOCACHE
    fix: "In the go row, have locateGoCache return a sentinel error (for example `errGoCacheOff`) when the trimmed output is `off`, held in a named constant beside goCacheReadme. Have Trim report it as Skipped with no error, beside the exec.ErrNotFound branch. In TestTrim add a subtest that runs `t.Setenv(\"GOCACHE\", \"off\")` and asserts that Trim returns a non-empty Skipped, an empty Dir and a nil error."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/buildcache/buildcache.go:131
    summary: The cutoff ignores that the go command refreshes an entry's mtime only when it is an hour old, so an entry used within the last MaxUnused can be removed, against the MaxUnused, Trim and package docs
    fix: "In internal/buildcache/buildcache.go add a constant `goMtimeRefreshInterval = time.Hour`, documented as the most by which the go command lets an entry's modification time lag its last use. In trimGoCache compare against `cutoff.Add(-goMtimeRefreshInterval)`, as the go command's own trim does. Change the package doc's 'so the time marks the entry's last use' to say the time lags the last use by at most an hour. In gotrim_test.go raise the taken `-a` row's age from 25h to 26h, and in buildcache_integration_test.go age `old` by MaxUnused plus 2h, so both stay past the widened cutoff."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/buildcache/buildcache.go:127
    summary: Executable cache entries, the directory-shaped -d entries the go command makes for cached binaries and refreshes on use, are skipped, so they stay under the go command's five-day bound
    fix: "In trimGoCache, accept an entry matching goCacheEntryPattern that is a directory as well as a regular file. For a directory entry whose own modification time is before the cutoff, add the sizes of the files inside it to bytes, count it as one file, and on apply remove it with os.RemoveAll. Update the package doc's 'removes only entry files' sentence to match. In TestTrimGoCache's seeded table add a taken row that is a 48h-old `<64hex>-d` directory holding one file, and a kept row that is a 2h-old one, then adjust wantFiles and wantBytes."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/cleanupcli/cleanup_integration_test.go:210
    summary: The clause cache["skipped"] == "" can never fire, because Report.Skipped is omitempty and an unskipped report decodes with the key absent, which compares as nil
    fix: "In internal/cleanupcli/cleanup_integration_test.go, read the field as `skipped, _ := cache[\"skipped\"].(string)` and test `skipped == \"\"` in the condition, in place of `cache[\"skipped\"] == \"\"`."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/buildcache/buildcache.go:147
    summary: trimGoCache's failure handling has no test, and its message names every failure a removal failure although a subdirectory that cannot be listed is counted too
    fix: "In trimGoCache change the error text to `build cache trim: %d entries or subdirectories failed under %s: %w`. In TestTrimGoCache add a subtest that seeds the cache, makes the `ab` subdirectory read-only with `permkit.Chmod(t, filepath.Join(dir, \"ab\"), 0o555)` and runs trimGoCache with apply true. It asserts a non-nil error, that the `ab` entry still exists and is not counted, and that the `cd` entry was removed and counted."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gateslot/runlog_test.go:808
    summary: No row of TestSweepRunLog lands the kept outputs exactly on the size cap, so changing `kept > outputMaxBytes` to `>=` passes unnoticed
    fix: "In TestSweepRunLog set `outputMaxBytes: 20`. With three 10-byte young logs, newest.log and middle.log then sum to exactly 20 and stay, and oldest.log, at 30, goes. wantRemoved is unchanged, and the cap's equality edge is now pinned."
  - id: F11
    severity: LOW
    class: consistency
    origin: handler
    location: "_lym/landing/summary.md#Why the Go cache grows"
    summary: The change description names another task of the tooling, the follow-up `agent-builds-trimpath`, which the rubric's tooling-names rule forbids
    fix: "In _lym/landing/summary.md, replace the sentence 'Exporting `GOFLAGS=-trimpath` to agent sessions is filed as the follow-up `agent-builds-trimpath`, since it is a hub config choice rather than a code change.' with 'Exporting `GOFLAGS=-trimpath` to agent sessions would let that share be reused; it is a hub config choice rather than a code change, so this change leaves it out.'"
  - id: F12
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/buildcache/buildcache.go:12
    summary: The package doc says a trim beside a running build only costs that build time, but a build that has just looked up an entry the trim then removes fails on the missing file instead of rebuilding
    fix: "In the package doc of internal/buildcache/buildcache.go, replace 'A build that wants an entry the trim removed rebuilds it, so a trim beside a running build only costs that build time.' with 'A build that looks up an entry after the trim removed it rebuilds it; a build that looked it up just before the removal can fail on the missing file, and passes when run again.'"
  - id: F13
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/cleanupcli/cli.go:43
    summary: The new help rows break the segment table's column, since the buildcache description and the logs continuation line start at columns the other rows do not use
    fix: "In the Long help of internal/cleanupcli/cli.go, align every segment row's description to one column that fits `buildcache`: pad batten, board, orch, scratch, logs and temp to the same width as `buildcache` plus two spaces. Indent the logs continuation line `gate run records and logs past theirs` to that column. Keep each line under the help's length cap."
---

### [BLOCKING] A bare scoper literal keys the go row

**Location:** `internal/buildcache/buildcache.go:63`
**Issue:** `PATTERN-code-conventions` requires a name that can go stale to be one named constant, and says a change never adds another literal of a language name.
The `trims` map keys its go row on `"go"`, beside the existing scoper literals in `internal/gateslot/config.go:73` and `:338` and `internal/gatecli/tiers.go:196`.
A rename of the scoper leaves `Trim` reporting `Skipped` with no error, so the trim stops without anyone noticing.

### [MEDIUM] The merge danger's blast radius is too narrow

**Location:** `_lym/landing/summary.md#Merge danger`
**Issue:** The log bound runs on every gate run's `WriteRunRecord`, not only in `lym cleanup`.
The trim deletes from the GOCACHE that the go command reports, which every Go build on the host shares, whatever the project.
`cleanup` names less than the diff can break.

### [MEDIUM] The skip for a host without the go command is untested

**Location:** `internal/buildcache/buildcache_integration_test.go:41`
**Issue:** `Trim`'s `errors.Is(err, exec.ErrNotFound)` branch, documented on `Trim` and in the change description, has no row.
`TestTrim` covers only the go row with go present and the `none` scoper.

### [MEDIUM] An apply with failed removals lists files that remain

**Location:** `internal/gateslot/runlog.go:306`
**Issue:** On apply, `sweepRunLog` returns `doomed` whole, including the paths whose `os.Remove` failed.
The cleanup `logs` segment prints that list under `removed` (`internal/cleanupcli/segments.go:144`), while the buildcache half counts only real removals.
No test reaches the sweep's list or removal failure paths.

### [LOW] GOCACHE=off fails the segment instead of skipping

**Location:** `internal/buildcache/buildcache.go:100`
**Issue:** `go env GOCACHE` prints `off` on a host with the cache disabled.
The go row then stats `off/README` relative to the cwd and fails every cleanup, with a way forward that misleads.

### [LOW] The cutoff ignores the go command's hourly mtime refresh

**Location:** `internal/buildcache/buildcache.go:131`
**Issue:** `markUsed` in `cmd/go/internal/cache/cache.go:369` refreshes an mtime only when it is at least an hour old, and the go command's own trim widens its cutoff by that hour (`cache.go:427-429`).
This trim does not widen its cutoff, so an entry used 23.5 hours ago can be removed, against the `MaxUnused` doc.

### [LOW] Executable cache entries are never trimmed by this row

**Location:** `internal/buildcache/buildcache.go:127`
**Issue:** `copyFile` makes a `-d` directory for a cached executable (`cache.go:598-617`), and the go command's own trim removes it with `RemoveAll` (`cache.go:460-461`).
The `IsRegular` filter skips these entries, so they wait out the five-day bound the board entry wants tightened.

### [LOW] The buildcache skip assertion is vacuous

**Location:** `internal/cleanupcli/cleanup_integration_test.go:210`
**Issue:** `Skipped` carries `omitempty`, so an unskipped report has no `skipped` key, and `nil == ""` is false.
The clause passes whether or not the segment skipped.

### [LOW] trimGoCache's failure path is untested and its message miscounts

**Location:** `internal/buildcache/buildcache.go:147`
**Issue:** No row covers a failed removal or an unreadable subdirectory.
The error text counts both as "removals failed".

### [LOW] The size cap's equality edge is unpinned

**Location:** `internal/gateslot/runlog_test.go:808`
**Issue:** With a 25-byte cap and 10-byte logs, the kept total never equals the cap, so `>` and `>=` both pass the test.

### [LOW] The change description names another task

**Location:** `_lym/landing/summary.md#Why the Go cache grows`
**Issue:** "filed as the follow-up `agent-builds-trimpath`" names a board entry of the tooling, which the rubric's tooling-names rule forbids in the change description.

### [NIT] The package doc overstates the trim's safety beside a running build

**Location:** `internal/buildcache/buildcache.go:12`
**Issue:** There is a window between the trim reading an entry's mtime and removing it.
In that window a build can refresh the entry and pass its path to the compiler, and that build then fails instead of rebuilding.

### [NIT] The help table's columns no longer line up

**Location:** `internal/cleanupcli/cli.go:43`
**Issue:** The `buildcache` row and the logs continuation line start their text at columns the other segment rows do not use.

## Rejected

- code-tests F4, the unpinned sort order of `SweepRunLog`'s result: only a human reads the order, in the cleanup listing, and no code reads it, so pinning it adds no value.
- code-correctness 6, leftover `.tmp-*` files from an interrupted atomic write: this predates the diff, needs a killed write to arise, and is not part of the retention change.
- code-scope's empty finding set stands: every hunk traces to a goal point, and goal G3 is answered by the description's analysis. I checked that analysis's one checkable premise: `_bolt/_lym/config/gate.yaml` sets `-trimpath` in every tier's GOFLAGS.

## Focus departures

- "how long the `buildcache` walk runs and whether the context stops it": I settled that the context bounds only the `go env` child and not the walk. I did not time a walk over a real cache of the size the board entry reports, since that needs the operator's cache and this review is read-only.
- "read the change description's sampling figures and conclusions against what the diff and its figures bear out": the sampled figures (300 entries, 35 untrimmed, 9% of bytes) come from a sampling run the diff does not hold, so I could not re-derive them. I checked only the premise that gate runs set `-trimpath`, and it holds.
