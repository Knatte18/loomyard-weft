```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I mapped each change in the diff to a goal point of the board entry, or marked it as forced by a change that does trace.

**Decisions.** The decision record has no `Added after Discussion` entries, and its other sections are empty. The decisions are the three goal points of the board entry under `## Goal`:
- G1: `lym beam status -vv` states whether it built the run listing or read the dobby's saved record, and states the record's age.
- G2: a way to force a freshly built listing, for measurement and debugging.
- G3: the Discussion and review guidance requires evidence that a prescribed measurement exercises the changed path.

**Changes and what they trace to.**
- C1: `View.RunsFrom`, `View.RunsListedAt`, the `RunsFromSaved` and `RunsFromBuilt` constants, the `ViewInput` fields and `BuildView` copying them (`internal/dobbyengine/view.go`). Traces to G1.
- C2: `Listing.WrittenAt`, `recordListing(now, …)`, the `passes.go` call site and the `dobbyengine` doc line "stamped with the tick's time" (`internal/dobbyengine/listing.go`, `passes.go`, `doc.go`). Traces to G1, since the record's age needs a write time.
- C3: `DobbyViewReader.runs` returns the listing it drew from, and `Read` fills `RunsFrom` and `RunsListedAt` and logs the source and age at Debug (`internal/battencli/dobbyreads.go:894-937`). Traces to G1.
- C4: `IgnoreSavedListing` and the `ignoreListing` field, the `--build-listing` flag, and the `buildListing` parameter of `dobbyStatus` and `readDobbyView` (`dobbyreads.go:832-843`, `internal/beamcli/status.go`). Traces to G2.
- C5: the two new rubric rules in `contracts/stencils/loom/loom-rubric-code-review.md` and `loom-rubric-discussion-review.md`. Traces to G3.
- C6: `beam status` moves from `cli.go` into `status.go`, and the ratchet entry is dropped (`a20626224`, `cmd/lym/filelength_test.go`). Forced by C4.
  - Under PATTERN-file-length, `cli.go` was listed at 1060 lines and may only shrink, so the flag code could not be added there.
  - The moved block matches the old one byte for byte apart from the file header and imports.
- C7: the `beam status` help shortened, with the long description moved into `internal/beamcli/doc.go`, plus the `machine_refused` and orch-directory sentences there (`2c2340495`, `bc43c6199`, `2b7082094`). Forced by C1 to C4.
  - The new paragraph about `runs_from` and `--build-listing` pushed the help over its length cap, so the page moved into the package doc.
  - The `machine_refused` and orch-directory sentences are carried over from the old help text, not new content.
- C8: the `internal/battencli/cli.go` package doc lines about ignoring the record and naming the source. Forced by C3 and C4.
- C9: the test changes in `internal/battencli/dobbyruns_integration_test.go`, `internal/dobbyengine/passes_test.go` and `internal/beamcli/dobbydeps_integration_test.go`. Forced by C1 to C4; the last is a signature update.

**Decisions and the changes that build them.**
- G1: C1, C2 and C3. With `-vv` the Debug line names the source and, for a saved record, its age. `runs_from` and `runs_listed_at` also appear in the JSON view.
- G2: C4.
- G3: C5, covering both the Discussion-Review and Code-Review rubrics.

**Findings:** none. Every change traces to a goal point or is forced by a change that does, and every goal point is built.

I created no throwaway repositories and made no tool calls.
