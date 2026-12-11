```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, find what reads or describes it and report anything the diff leaves wrong.

**Per change, the set found and whether it is covered**

1. **`planparser.RefFile`: an unparsed glyph now reports no file** (`internal/planparser/targetdirs.go:155-173`)
   - `batcher/estimate.go:331` (`loadCard.addFile`): covered. The symbol is no longer opened, and `TestPeakContext` has a new subtest for it.
   - `batcher/dag.go:183` (`cardFootprint`): covered. The symbol adds no file key.
   - `loomshed/docgo.go:195,208`: covered. A `#` ref never equalled a `doc.go` path, so nothing changes.
   - `planparser/nestedmodules.go:84`: covered. No `go.mod` ref has a `#`.
   - `pythonseed.go:14`, `csharpseed.go:21`: covered. Under a python or csharp plan, `checkGlyphMalformed` already rejects an unparsed `#` ref. Under a `none` plan on a csharp hub, the seed changes from a bogus File to an empty seed. `dotnetimpact/derive.go:98-111` falls back to a whole scope either way; only the reason text differs.
   - Sibling readers built on `refUnit` (`RefScope:181`, `targetDir:336`, `seedByPath` in `seed.go:69`): **not covered**. They still read an unparsed glyph as a path (finding 1).
   - Docs: the `RefFile` doc comment and `internal/batcher/doc.go:91` are updated. No other doc, spec or `pattern/` file names `RefFile`.
2. **New `planparser.UnparsedGlyph` and the `gateUnparsedGlyph` ledger entry** (`glyphref.go`, `shape.go`)
   - PATTERN-sole-parsers ref-shape rule: covered. The ref-kind decision goes through `lookup` and the ledger, and the gate constant and its ledger key are added together.
   - `TestLedgerCompleteness` (`shape_test.go:154`) and the gate-to-ledger sync meta-test hold by construction. No test lists gates one by one (no test names `gateDiskCheckedTarget` either).
3. **New dag edge for a card that names an unparsed glyph** (`dag.go:205-217`)
   - Doc comment on `Batch` and the package doc's dependency list (`internal/batcher/doc.go:94-103`): covered.
   - `UnmetDependency` and its callers `runplan/pending.go:58` and `websterengine/rebaseline.go:205`: covered. They share `buildCardGraph`. A begun batch built under the old rule, such as `{1, 7}`, now fails with `ErrPartitionMismatch`, which has its own way forward. That is the intended effect, and the summary states it.
   - Tests: `TestDAGBatchifier_KeepsDependenciesInOrder` has new rows for both edge directions.
4. **`weaverengine.clipBytes` now keeps the head and the tail** (`run.go:781-797`)
   - `truncateCause` (`run.go:771-779`) and its doc: covered. Its bound is still `stuckReasonBytes` per part.
   - The `stuckReasonBytes` comment (`run.go:52-54`): covered. It states only the bound.
   - The #439 path: `runplan/pending.go` returns the error, `weaverengine/run.go:220` passes it to `stopReason`, which calls `truncateCause` and then `clipBytes`, and `shedadapters/weaver.go:91-92` hands it to `claimConflict`, which only prefixes it. No other truncation lies on this path: covered.
   - Tests asserting the old trailing cut: only `run_test.go:613`, which is updated.
   - Docs: neither `shedadapters/doc.go` nor `contracts/specs/loom-status-spec.md` describes the clip.
5. **Commit messages and departures**
   - 82bdc1ed1 and 53e954bb5 each carry a `Root-Cause:` trailer.
   - a9265f935 is a refactor-style fix with no trailer, and none is required.
   - No `Pattern-Departure:` or `Loosened-Check:` trailers appear, and none are needed.
   - No PATTERN changes are declared, and no stencil is changed.

**Findings**

1. LOW, consistency, `internal/planparser/targetdirs.go:181-196` (`RefScope`), `:336-351` (`targetDir`), and `internal/planparser/seed.go:69-77` (`seedByPath`)
   - Summary: the new `RefFile` contract says an unparsed glyph names no file, but the other readers built on `refUnit` still read it as a path.
   - Under `none`, `src/Core#Casing.Configure(double)` reaches each of them as follows:
     - `RefScope` returns it as a file scope, with `isFile` true.
     - `targetDir` maps it to directory `src`, not `src/Core`, so the dag footprint and the estimator's package entries key on `src`.
     - `seedByPath` seeds it as `Seed.File` on a hub whose plan kind is `none`.
   - Evidence: `refUnit` at `targetdirs.go:389-410` falls back to `return body, false, true` for any ref the plan's language cannot parse. `hasFileExtension` at `normalize.go:124-130` accepts the `.Configure(double)` suffix. The only guard is in `RefFile` at `targetdirs.go:165`.
   - Fix: move the `UnparsedGlyph` check into `refUnit`, returning not-ok there. That gives every sibling the same contract. Alternatively, record why the siblings are left alone.

Tool calls:
1. Grepped `internal/weaverengine`, `docs`, `contracts`, `pattern` and the package `doc.go` files for clip, stuck-reason and dependency-rule text. The manifest held no search of docs or tests outside the changed files.
2. Grepped the weaver tests for other `"..."` assertions, and the loom-status spec and the `shedadapters` and `weaverengine` docs for stuck-reason wording. This checked for assertions or docs tied to the old trailing cut.
3. Read the `runplan/pending.go:45-75` and `websterengine/rebaseline.go:195-215` call sites. The manifest named these `UnmetDependency` callers by line only.

I created no throwaway repositories.
