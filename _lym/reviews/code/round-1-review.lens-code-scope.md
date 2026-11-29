```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to a goal point of the decision record.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds the board entry, and the record has no `Added after Discussion` entries.
- G1: remove `NewIndex`, or give it a production caller.
- G2: on removal, its test callers move to `NewSlottedIndex` with a nil slot pool and nil progress, or to a helper in a `_test.go` file.
- G3: the package doc stops naming `NewIndex`.
- G4: `NewSlottedIndex`'s doc comment stops naming `NewIndex`.

**Changes, each with the decision it traces to.**
- C1: `internal/planglyph/index.go` deletes `NewIndex`. Traces to G1.
- C2: `internal/planglyph/index.go` rewrites `NewSlottedIndex`'s doc comment. Commit f88633e only re-breaks its lines. Traces to G4. Carrying over the forwarding and matcher statements is forced by C1, since the contract would otherwise be lost.
- C3: `internal/planglyph/doc.go` names `NewSlottedIndex` in place of `NewIndex`. Traces to G3.
- C4: test callers in `loomcli`, `loomshed`, `webstercli` and `websterengine` now call `NewSlottedIndex(…, nil, "", nil)`. Traces to G2, first option.
- C5: in `planglyph`'s own tests (`index_test.go:58` and `:251`, `delta_integration_test.go:122`), the callers now build `index{matcher: …, loader: defaultTypesLoader}`. This is forced by C1 and G2. `NewSlottedIndex` would install `goListLoader`, while these tests ran on the failing loader through `TestMain`'s swap. Building the struct literal keeps that loader. It is in substance G2's second option, test-side construction, with no new production code.
- C6: `defaultTypesLoader` moves from `typesload.go` to `testmain_test.go`, and `TestMain`'s swap is dropped. This is forced by C1: once `NewIndex` is gone, only tests read the variable. Its production comment "the loader the exported plan gate entry points use" would have gone stale, and PATTERN-test-only-code puts test-only code in `_test.go`.
- C7: the allowlist reasons in `cmd/lym/treesitterlink_integration_test.go` name `NewSlottedIndex`. Forced by C1, since the reasons named the removed function.

**Decisions, each with the changes that build it.**
- G1: C1.
- G2: C4 and C5, with C6 supporting C5.
- G3: C3.
- G4: C2.

**Findings: none.** Every change traces to a goal point or is forced by one, and every goal point is built. No commit carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none. The context already held the diff, the decision record and the commit log.
