```yaml
lens: code-scope
outcome: reported
```

Code-scope lens: I traced the diff's changes to the Goal points of the decision record. The record has no `Added after Discussion` entries.

**Per decision: the changes that build it**
- Red-first 1, the `python-checkout` kind: `RedFirstPythonCheckout` and its name in `redFirstKindNames` (`internal/langtable/langtable.go`), its `redFirstKinds` entry (`internal/gatecli/redfirst.go`), the python row's `red_first: python-checkout` (`languages.yaml`), and the red-first line in `docs/languages.md`'s kinds table. Built.
- Red-first 2, run as `dotnet-checkout` does: `pythonRedFirstCall.run` exports the base and calls `keepHeadTestSide`. It runs the changed tests once per node tier (`internal/gatecli/redfirstpython.go`). Built.
- Red-first 3, the `.venv` link through `fslink` and no shared build: `linkVirtualEnvironments` and `removeLinks`, and the row keeps `red_first_shared_build: false`. Built.
- Red-first 4, `pythonimpact` names the changed tests and their node ids, and `{targets}` renders them: `ChangedTests` and `ChangedTest.Node` (`internal/pythonimpact/changedtests.go`), and the targets built from `test.Node()` in `run`. Built.
- Red-first 5, a JUnit file of its own per tier run, outside the checkout, kept after counting, read at any exit code: `testRequest.junitFile` (`cli.go`), the `tiers.go` field passed to `tierRun.junitFile`, the per-tier `junitPath` under the temp dir, and `judgePythonRedFirst` through `readJUnitResults`. `invocationResults.finish` already keeps a caller-named file. Built.
- Red-first 6, no interpreter is found or run: nothing in the diff looks up an interpreter. Built.
- Plan glyphs 1, quarry v0.5.0: `go.mod` and `go.sum`. Built; the tree-sitter-python v0.25.0 indirect bump is forced by the quarry bump.
- Plan glyphs 2, the python row's `plan` group: `glyph_alphabet: python`, `test_files`, `kind: python` and `formatter: none` in `languages.yaml`. The glyph checks, the mismatch evidence and the citations follow from the row data: `validate.go:186,203` and `glyphref.go:59` read `GlyphAlphabet` and `SourceExtensions`. Built.
- Plan glyphs 3, the `python` plan kind: in `planKindNames`, the `planKinds` entry `{seedsPython: true}` with no `goToolchain`, the kinds table line, and `CardPythonSeeds` (`internal/planparser/pythonseed.go`). Built.
- Plan glyphs 4, `card_as_diff: false` and a `--card` scope derived from the seeds, with the fallback to whole: `languages.yaml`; `pythonScope`'s card branch and `pythonShare` (`pythonscope.go`); `derivePythonScope` (`scopekind.go`); and `DeriveCards` (`internal/pythonimpact/derive.go`). Built.
- Delivers and Exports: `pythonimpact.ChangedTests`, `langtable.RedFirstPythonCheckout` with its `redFirstKinds` entry, `redfirstpython.go` beside `redfirstdotnet.go`, the plan group, the `python` kind and the card derivation are all present.

**Per change: the decision it traces to**
- `redfirstpython.go` and its `redfirst.go` wiring and help text trace to Red-first 1–5.
- `changedtests.go` traces to Red-first 4. The `lex.go` change, which adds a token offset and keeps a number's literal text, is forced by it: the offset gives a definition's column and the text tells a changed number apart.
- `cli.go` and `tiers.go` (`junitFile`) trace to Red-first 5.
- In `redfirstdotnet.go`, the extraction of `keepWorkingTreeText` is forced by Red-first 2, which asks for the dotnet way and now shares the copy.
- `languages.yaml` and `langtable.go` (the kinds) trace to Red-first 1, Plan glyphs 2, 3 and 4.
- `TestFiles.NamePrefixes`, the `name_prefixes` key, and the `IsTestFile` and `DeclaresTestFiles` changes are forced by Plan glyphs 2. "Its `test_files` patterns" for pytest's default `test_*.py` cannot be said with suffixes only. The `docs/languages.md` `name_prefixes` line is forced with it.
- `ParseRef`'s fallback to a Go self glyph under every non-Go alphabet (`glyphref.go:65`) is forced by Plan glyphs 2: a citation of a `.py` path canonicalizes to a Go-alphabet self glyph, which the Python alphabet rejects.
- `plankind.go` and `pythonseed.go` trace to Plan glyphs 3.
- `pythonscope.go`, `scopekind.go` and `DeriveCards` trace to Plan glyphs 4.
- `go.mod` and `go.sum` trace to Plan glyphs 1.
- The `doc.go` edits in `gatecli`, `planparser` and `pythonimpact` are forced: each documents a traced change.
- The test edits are forced. `gateslot/config_test.go`, `langtable_test.go`, `glyphref_test.go` and `planlanguage_test.go` assert the row facts the change alters. The new tests `redfirstpython_test.go`, `pythonseed_test.go`, `changedtests_test.go` and `TestDeriveCards` cover the traced code.

**Findings**

None. Every change traces to a Goal point or is forced by one, and every Goal point has a change that builds it.

Tool calls:
1. A grep of `internal/planparser` for `language-mismatch`, `SourceExtensions` and `GlyphAlphabet`. It confirmed that the mismatch and citation checks read the row's data, so naming the alphabet turns them on with no further code change. My context did not hold the `validate.go` call sites.

I created no throwaway repository.
