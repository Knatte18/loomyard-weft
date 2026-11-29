# planglyph: remove NewIndex, which no main package reached

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` failed on main:
`planglyph.NewIndex` had lost its last production caller, so only tests reached it.
This change removes it.

## What changes

- `internal/planglyph/index.go` drops `NewIndex`.
  `NewSlottedIndex`'s doc comment now carries the contract `NewIndex` used to describe, the forwarding methods and the matcher,
  and no longer names `NewIndex`.
- `internal/planglyph/doc.go` names `NewSlottedIndex` as the real `planindex.Index`.
- `defaultTypesLoader` moves from `typesload.go` to `testmain_test.go`.
  Only tests read it after the removal.
  It is now declared as the failing loader directly, replacing the process-global swap in `TestMain`.
- Test callers outside `planglyph` call `planglyph.NewSlottedIndex(fabricengine.NewReferenceRule(), nil, "", nil)`.
  With a nil slot pool and nil progress it builds `goListLoader{timeout: typesLoadTimeout}`,
  the same loader the removed `defaultTypesLoader` held,
  so those tests load types as before.
- `planglyph`'s own tests that called `NewIndex` build `index{matcher: …, loader: defaultTypesLoader}` directly.
  They keep the failing loader that stops an untagged test from spawning `go list`.
- The reasons in `cmd/lym/treesitterlink_integration_test.go` name `NewSlottedIndex`.

## Design decisions

- `NewIndex` is removed rather than given a production caller:
  production code already builds the index with `NewSlottedIndex`, and a nil pool covers the unslotted case.
- `docs/research/no-fake-other-modules/webster-shed.md` still names `planglyph.NewIndex`.
  It is a research record of a past survey and stays as written.

## Merge danger

**Door:** two-way
**Blast radius:** tests
