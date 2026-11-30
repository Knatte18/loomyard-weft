```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, covering what the diff forces outside the lines it touches.

**Per change: the affected set found**

| Change | Set found | Covered? |
|---|---|---|
| `StencilSource` and `StencilBaseByStamp` move to `internal/stencilsource` | Callers in `cmd/lym/stencilseed.go`, `stencilcli/cli.go` and `diff.go`; the moved tests; `stencilhistory.go` references; `docs/overview.md` stencil row | Covered |
| Four new path-taking reads | `fabricengine/doc.go` paragraph; `warpforward.go` file comment | Covered |
| New `RunRecordPaths` and `StatusCodec` fields | `fabriccli` installer and its test; the two partial installs (`pushdeferral_`, `takeoverrun_integration_test.go`), the only others the search found; both packages' doc comments | Covered |
| `Pull`, `UpstreamRunUnfinished`, `ReturnToPreviousTransition` and replay refuse an unsupplied seam | `Pull` doc comment; `fabricengine/doc.go` Required seams section; installer reached by `lym` and `hubforge` | Covered |
| Code-tip settle moves to the core, with its tests moved to `shedengine` | `pattern/PATTERN-run-fsm.md` names the moved test | **Not covered (F1)** |
| Ended-set and Finalize rules move | `landing.go`, `originreconcilemoves.go`, `finalizeEntered` comment; removed symbol names | Covered |
| Replay, pull, Bolt pull and hub pull recast as flows | `outcomeClassOf`; `pushclassified.go` retry callers; ended-set reader scan in `boltreplay_test.go` | **Scan not extended on the Bolt side (F3)** |
| `IsSeedCommit` moves | `stencilcommit.go` file comment; no other caller | Covered |
| Reconcile recast; `applyStaleRemoval` and `markVanishedMidWalk` change shape | Test file headers; the `applyStaleRemoval` test doc comment | **Comment stale (F2)** |
| Deleted and moved tests and helpers | No unused `ForTest` export found by the search. `docs/research/no-fake-other-modules/` names old helpers, but it is a dated inventory | Covered |
| New `hubforge/trailers.go` and the `Pattern-Departure: PATTERN-fabric-boundary` trailer | The entry bars a non-owner file from side-named spellings, so the departure holds | Covered |
| Declared PATTERN changes; stencil wording | None declared; no stencil in the diff | Nothing to raise |

**Findings**

**F1. MEDIUM, `consistency`.** `pattern/PATTERN-run-fsm.md:78`
- The background still says `TestReturnToPreviousTransition` in `internal/fabricengine` holds the "A missing code tip waits" rule.
- The diff deleted that test from `fabricengine` and recreated it in `internal/shedengine/takeoverrun_integration_test.go`. `TestOriginCodeTip` stays in `fabricengine`.
- D7 and the first acceptance criterion require a PATTERN background naming a moved symbol to move in the same change.
- Fix: name `internal/shedengine` for `TestReturnToPreviousTransition`.
- Evidence: `pattern/PATTERN-run-fsm.md:78-79` and the diff pieces for `codetipsettle_integration_test.go` and `shedengine/takeoverrun_integration_test.go`.

**F2. NIT, `consistency`.** `internal/fabricengine/reconcile_stale_removal_test.go:173`
- The test doc comment says "`applyStaleRemoval` must not set Action to `stale_removed` or append a removed-detail".
- `applyStaleRemoval` now only removes one junction and strips its exclude entry. The action and detail come from `fabriccore.AfterStaleRemoval`.
- Evidence: lines 171-175 of that file, and the `reconcile.go` hunk that rewrites `applyStaleRemoval`.

**F3. LOW, `consistency`.** `internal/fabricengine/boltreplay_test.go:176-182`
- The scan "The ended-set and owner readers and the replay log name no board file" lists only `Bolt.endedByOrigin` and `Bolt.logReplay` for `bolt.go`.
- The Bolt pull no longer goes through `endedByOrigin`. Its ended-set reads are now in the new `boltPullSteps.readEndedCandidates`, `boltPullSteps.read` and `boltPullSteps.replay`, none of which the scan covers.
- The diff added `Fabric.weftEndedCandidates` to the `pull.go` row but made no matching change for `bolt.go`.
- Evidence: the readers map at those lines, and `bolt.go:381-492`.

**Tool calls**
1. Search for seam struct installs, removed symbol names and remaining shed imports: the manifest's search did not cover these.
2. `boltreplay_test.go` scan section and unused `ForTest` exports: only a one-line hunk of that file was in context.
3. Searches over `docs`, `pattern`, the `fabriccli` doc and remaining scratch-link assertions: rule documents and other tests naming the moved files were not in context.
4. `PATTERN-run-fsm.md` section, `docs/overview.md` package mentions and the fake inventory: these background files and docs had not been read.
5. The rest of call 1's saved output, plus a search for comments naming reshaped functions: call 1's output was truncated.
6. The stale-removal test comment, `fabriccli/doc.go` and PATTERN mentions of the changed verbs: none of these spans was in context.
