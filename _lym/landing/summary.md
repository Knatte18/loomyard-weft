# fabricengine: comments keep only contract and reason

The engine's comments now say only what the code does not.
That is a function's contract where its name and signature leave it open, and a non-obvious reason.
The engine's verb rules live in `internal/fabriccore`, so comments that restated them are gone.
`PATTERN-fabric-core` and `PATTERN-gitrepo-client-boundary` now describe the engine as it works after the runner-registry change.
No code changes.

## What changes

- **`internal/fabricengine/doc.go`** shrinks from 804 to 95 lines.
  It now documents only the package: the executor loop, the snapshot reader, the runner registry, where the guards and locks sit, the mutation record and the seams.
  The per-verb sections are gone, since their refusals, orders and verdicts are `internal/fabriccore` rules.
  Those sections covered pull, origin reconcile, commit and push, add and remove, merge, clone and the one-repository layout, and the Windows verification note.
- **Comments in the engine's production files** are cut to contracts and reasons.
  Kept: a doc comment on every exported symbol, each file's header, every directive line, and the reasons behind lock order, race windows, containment and destructive checks.
  Removed: step narration, history, rule detail the core decides, lists of cases and cross-references.
  Over the package's production files, comment lines fall from 8,196 to 4,416, and total lines from 35,078 to 31,300.
  The only non-comment lines touched are struct fields.
  Five `CloneResult` fields, `SyncOptions.SkipPush` and three `WarpJunction` fields had end-of-line comments, which moved above them.
  Elsewhere gofmt realigned field columns where a comment between fields was removed.
- **`PATTERN-fabric-core`**: the entry line and its background now say that the engine reads a field once a phase unless an answer names it stale, runs one runner per action kind, and has broad flow tests only.
  The Tests section drops the rule that a narrow engine test goes only when a core row covers it.
  Now the engine holds no narrow test of a rule, helper or corner, whether or not a core row covers it.
  The line and the background drop "fabric's tests import no module above fabric", which `PATTERN-fabric-boundary` already states and `TestFabricTests_ImportNothingAboveFabric` enforces.
- **`PATTERN-gitrepo-client-boundary`**: the entry line and its background state that fabric parses no git output; `gitrepo` and `dotgit` do.
- **Stale pointers**: `pattern/PATTERN-lym-files.md` and `docs/overview.md` no longer point at package-doc text that is gone.
  The Windows verification note and the removal rationale were both in it.

## Design decisions

- The mutation record keeps a short section in `doc.go`.
  `cmd/lym/destructiveguard_test.go` points at it and names `TestMutationRecord_FabricengineProductionSource` as its guard.
- The guard section still names the destructive primitives.
  The allowlist entries for `doc.go` in `cmd/lym/destructiveguard_test.go` and `cmd/lym/uncontainedwrite_test.go` stay accurate.

## To check

- Comment cuts lose information by design.
  Skim the longer deletions in `destroy.go`, `junction.go`, `mergelifecycle.go`, `refscanner.go` and `commitweftpaths.go` for a contract a caller relies on that no longer appears in a comment.
- No test was run for this change.
  `go build` and `go vet` pass on `./internal/fabricengine`, and `gofmt -l` reports nothing.

## Merge danger

**Door:** two-way
**Blast radius:** fabricengine
