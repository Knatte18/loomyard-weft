```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered:**

- **Removed `CardCSharpSeeds`, `CardPythonSeeds`, `CSharpSeed`, `PythonSeed`, `importimpact.Seed`, and the `seedsCSharp`/`seedsPython` flags; added `CardSeeds` and `Seed`.**
  - Callers (`gatecli` `scopekind.go`, `dotnetscope.go`, `importscope.go`, `dotnetimpact`, `pythonimpact`, `importimpact`) are covered.
  - Tests (`dotnetimpact` and `pythonimpact` `derive_test.go`; `planparser` `seed_test.go` replacing the two deleted seed tests) are covered.
  - `planparser/doc.go:68` and `pythonimpact/doc.go:30` are covered.
  - A repo-wide search for the old names in Go, md, yaml and tmpl files finds no other reference: covered.
  - `internal/planparser/doc.go:138` is not covered. It still says a none-kind plan's paths "seed a C# or Python test scoper".
- **Removed `pythonScope`, `derivePythonScope`, `pythonShare` and `pythonscope.go`; added `importScope` and `deriveImportScope`.**
  - `gatecli/scope.go:248` comment and `gatecli/doc.go` are covered.
  - No test references the removed names: covered.
- **Changed `--card` fallback message to "seeds no targets of the &lt;row&gt; row".**
  - No test, doc or stencil asserts either the old or the new text (searched `internal`, `docs`, `stencils`): covered.
- **New `importimpact.SkipsDir`.**
  - `scanTree` and `typescriptimpact` `otherPathsReason` call it: covered.
- **New scope kind `typescript-test-files`.**
  - `langtable` `scopeKindNames`, the `gatecli` `scopeKinds` registry, the `docs/languages.md` concern table, and the literal-scan exempt set (`literalscan_enforcement_test.go:44`) are covered.
  - `pattern/PATTERN-language-table.md:40` names `internal/pythonimpact` only as an example ("such as"), so it is not stale: covered.
- **New `typescript` row: shell guard extensions, build config base names, plan languages, farm languages.**
  - The `langtable_test.go` lists are updated.
  - No doc or stencil hard-codes the extension or build-config lists (search came back empty): covered.
  - `docs/languages.md` plan-kind row is updated: covered.
- **New package `internal/typescriptimpact`.**
  - `docs/overview.md` tree entry and `--card` paragraph are covered.
  - `gatecli/doc.go` typescript paragraph is covered.
- **Commit messages and departures:** no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and the directive declares no PATTERN changes, so there is nothing to check.

**Findings:**

1. **LOW, consistency** — `internal/planparser/doc.go:138`. The package doc still reads "A plan of the none kind runs no glyph check, and the files its cards name by path seed a C# or Python test scoper." After D4 a none-kind plan seeds through the hub row's plan kind, or by path on a hub whose kind is none too, as the TypeScript row is now. Nothing ties it to C# or Python any more. Evidence: `internal/planparser/doc.go:138` against `internal/planparser/seed.go` (`CardSeeds`, `seedByPath`) and `plankind.go` (`langtable.PlanNone: {seed: seedByPath}`).
   - Fix: reword it to say a none-kind plan seeds a test scoper through the hub row's plan kind, and by path on a hub whose kind is none.

Tool calls:
1. Searched the repo for the removed symbols, for `python-test-files` and for the row names in `docs/languages.md`. My context had no search of callers or docs beyond the diff.
2. Grepped the `pattern/` backgrounds and docs for the scope packages. Needed to see whether any rule document lists the scope kinds or the exempt packages.
3. Read the card-seed wording in `docs/python-hub.md` and `gatecli/doc.go`, grepped for stale "C# or Python" seed wording, and grepped for hard-coded extension lists. Needed to see whether any sentence outside the diff still describes the old seeding.

No throwaway repositories were created.
