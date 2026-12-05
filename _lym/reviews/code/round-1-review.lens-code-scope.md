```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: I traced each hunk of the diff to the board entry's goal points.

**Decisions** (the board entry's goal points; the record has no `Added after Discussion` entries):
- **G1**: lym trims the Go build cache by itself, with no hand-run `lym cleanup --apply` (Operator decision).
- **G2**: the prime's dobby runs the trim once a day.
- **G3**: it also runs it after a landing batch, when the last trim is older than some hours.
- **G4**: check whether `farmserve` grows a Go cache the same way, and trim it there too if it does.
- **G5**: a dobby test shows a due trim running and a recent one skipped.

**Per change:**
- **C1** `internal/dobbyengine/cachetrim.go`: the due rule, the trim goroutine and the outcome log. Traces to G1, G2 and G3.
- **C2** `state.go`, the `State.CacheTrim` field. Forced by C1, which needs a memory that survives a restart. Traces to G2 and G3.
- **C3** `tidy.go`, `countLandings` setting `CacheTrim.LandedSince`. Traces to G3.
- **C4** `loop.go`: the `Deps.TrimBuildCache` seam, the `daemon` fields, the trim call in `tick` and the tick's doc line. Traces to G1 and G2.
- **C5** `internal/beamcli/dobbyprime.go` `hubCacheTrim`, wired in `dobbydeps.go` on the prime alone. Traces to G1.
- **C6** moving the upkeep call out of `dobbydeps.go` into `hubUpkeepCall`, and lowering the ratchet to 1587. Forced by C5:
  - `dobbydeps.go` is a ratchet-listed file at 1596, and PATTERN-file-length fails a listed file past its entry.
  - Adding the wiring line would have pushed it past 1596.
  - Lowering the entry to the new count is what the pattern requires.
- **C7** `intake.go`: the `stepFailed` message no longer says "intake or triage". Forced by C4, which reuses `stepFailed` for the trim step.
- **C8** the docs: `dobbyengine/doc.go`, `beamcli/doc.go` and the `buildcache` line in `docs/overview.md`. Forced by C1, C4 and C5.
- **C9** `cachetrim_test.go` `TestTrimBuildCache`. Traces to G5.

**Per decision:**
- **G1**: built by C1, C4 and C5.
- **G2**: built by C1, C2 and C4.
- **G3**: built by C1, C2 and C3, but only for landings into the prime (finding 1).
- **G4**: no code change, and that holds.
  - The change description's design decision says the farm's Go cache lives in the RAM root under the shared bound.
  - `internal/farmserve/golang.go:79` puts GOCACHE in the RAM root, and `golang.go:100` lists the build cache's files among the items a trim may remove.
  - `internal/farmserve/doc.go` says every language's caches share one bound, and a trim removes the least recently used items once a grant finds them over it.
  - So the farm already trims that growth.
- **G5**: built by C9's table of due and recent trims.

**Findings**

1. **LOW, scope.** `internal/beamcli/dobbydeps.go:610`, the prime's `Landings` seam, read by `internal/dobbyengine/tidy.go` `countLandings`.
   - Summary: G3 is only partly built. Only landings into the prime mark a trim as due; a landing batch into a beam on the same machine never does, although both builds fill the same machine-wide cache.
   - Evidence: `internal/battencli/dobbyreads.go:606-619`. `DobbyLandings` reads `dobbyParentRuns(prime, geom, parents)`, so only the runs whose parent is this worktree, the prime.
   - Mitigation: the daily trim still covers beam landings within 24 hours.

No other change lacks a decision, and every other decision is built.

Tool calls:
1. `grep` of `dobbydeps.go` for `parents` and of `battencli/dobbyreads.go` for `DobbyLandings`. My context held the `Landings` wiring but not which runs `DobbyLandings` reads.

I created no throwaway repository.
