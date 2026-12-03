```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what calls, reads, asserts or documents it, and check whether the diff leaves any of those wrong.

**Per change, the set found and whether it is covered**

- **`Listing` gains `written_at`, and `recordListing(now, runs)` gets a new signature.**
  - `recordListing` has one caller, `internal/dobbyengine/passes.go:244`, and the diff updates it.
  - `ReadListing` has one production reader, `DobbyViewReader.runs`, and the diff updates it.
  - The record is written through `state.WriteJSON`, which keeps unknown keys, so an older dobby binary tolerates the new key (PATTERN-tolerant-records).
  - The `internal/dobbyengine/doc.go` bullet on the record now says it is "stamped with the tick's time".
  - `TestDrivePasses_RecordsTheListingItRead` asserts the stamp.
  - Covered.
- **`View` and `ViewInput` gain `RunsFrom` and `RunsListedAt`, with the constants `RunsFromSaved` and `RunsFromBuilt`.**
  - `BuildView` has three callers: `battencli/dobbyreads.go:924`, which sets the fields, and `leftover_test.go:286` and `view_test.go:331`, which leave them empty. Both new fields are dropped from the JSON when empty, so the `cmp.Diff` expectations still hold.
  - The window caller at `battencli/overview.go:738` draws only lines and is unaffected.
  - `docs/overview.md` and `contracts/orchrole/orch-role.md:522` describe neither the view's JSON keys nor the listing record, so nothing there goes stale.
  - The `beamcli/doc.go` status section and the `battencli/cli.go` package doc paragraph are updated to match.
  - `omitzero` is fine: `go.mod` is on Go 1.26 and the tag is already used elsewhere.
  - Covered.
- **`DobbyViewReader.runs` gains a third return value, and `IgnoreSavedListing` is new.**
  - `runs` is private and called only from `Read`.
  - `IgnoreSavedListing` is called from `beamcli/status.go:178` and from the integration test.
  - Other users of `NewDobbyViewReader` (`overview.go:738` and `cancel_integration_test.go:142`) keep the default path.
  - Covered.
- **The Debug line on each `Read`.** `-vv` sets verbosity to Debug (`internal/logger/logger.go:56`, wired in `cmd/lym/main.go`), so the help's "with -vv a debug line" claim holds. Covered.
- **`dobbyStatus` and `readDobbyView` gain a `buildListing` parameter, and `--build-listing` is new.** The only callers are `status.go:86` and `dobbydeps_integration_test.go:660`, and both are updated. Covered.
- **`status` is moved from `cli.go` to `status.go`.**
  - The block moved unchanged; the only differences are the new file's header and imports.
  - `cli.go` is now 905 lines, so dropping its ratchet entry is correct (PATTERN-file-length).
  - `status.go` is 181 lines and `dobbyreads.go` 967, both under the cap.
  - The shorter `Long` help answers the cap in `cmd/lym/clitree_test.go:281`, and the text it dropped now sits in the `beamcli/doc.go` status section.
  - Covered.
- **The two stencil rubric bullets.** Each is a new bullet between existing ones; no existing rule is dropped, weakened or contradicted. A stencil is the repository's own subject, so naming it is no tooling-name finding. Covered.
- **The repository's own rules.**
  - The doc comments name config keys in full (`beam.max_runs`, `beam.hub_max_runs`), and the help renders them through `maxRunsName()` and `hubMaxRunsName()` (PATTERN-config-key-names).
  - The flag name is a single named constant, `buildListingFlag` (PATTERN-code-conventions).
  - Covered.
- **Declared PATTERN changes.** The directive declares none. Nothing to check.
- **Commit messages and departures.**
  - `c63aae7f5` carries a `Root-Cause:` trailer naming the reader drawing from the record with no visible source.
  - No `Pattern-Departure:` or `Loosened-Check:` trailer is present, and none is needed: the test only adds assertions and then builds a fresh reader before the cases that follow.
  - Covered.
- **`docs/research/hub-services-cpu-profile.md:107`** says "`lym beam status -vv`, which lists the runs the way a dobby tick does". It is a dated measurement report, exempt under the prose rules, and the diff changes neither the report nor the case it measured. No finding.

**Findings**

None.

**Tool calls**

1. Grepped for `ReadListing` and `ListingPath` readers and for docs and stencils naming the listing or `beam status`: the manifest had no repository-wide search for them.
2. Grepped `docs/overview.md`, `docs/reference` and the orch role for dobby view keys, and the CLI tests for the `Long` length cap: needed to confirm whether any doc or test reads the changed output and help.
3. Grepped `docs/overview.md` and the orch role for "listing": to rule out a stale description of the listing record.
4. Checked the `go.mod` version and other `omitzero` uses, and read `logger.go` lines 295–315: to confirm the `omitzero` tag works and to see how verbosity is set.
5. Grepped for `SetVerbosity` and the `-v` count wiring: to confirm `-vv` reaches Debug, which the help text claims.

I created no throwaway repository.
