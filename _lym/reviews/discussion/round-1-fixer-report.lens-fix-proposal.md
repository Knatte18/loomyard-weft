```yaml
lens: fix-proposal
outcome: reported
```

The fix-proposal lens: I challenged the review proposals the fixer carried out, building cases where a proposal is wrong or breaks the artifact.

Proposals challenged: F1, F2, F3, F5, F6, F7, F8, F9, F11, F12, F13, F14. F4 is out of this lens's scope because the fixer marks it fixed differently.

**MEDIUM: under F5's reading, the fixer cap matches no test file for a plan whose row has no patterns.**
- Changed text: D2 rationale ("the landing's fixer cap reads the plan's row's patterns for a recipe with a plan…") and the D5 sub-bullet ("for its test files the plan's row's patterns for a recipe with a plan and the union of every row's patterns otherwise").
- Today a language with no matcher treats every path as a test file. `internal/planparser/reviewclass.go:78-79` says "A language absent from the map, including "none", has no matcher. IsTestFile reads every path of such a language as a test file". `IsTestFile` returns true when the language has no matcher (`reviewclass.go:105-106`).
- `fixerTestFileMatcher` also reads a plan that does not parse as `none` (`internal/loomcli/landingdeps.go`). So for a `none` plan, or a plan that fails to parse, the fixer cap refuses every path.
- D2 says plan-group facts are "each absent for a language whose plans have none". The `none` row therefore holds no patterns, and the python row holds none until `python-plan-glyphs`.
- Read literally, "the plan's row's patterns" with none present matches nothing. The fixer cap would then accept test-file edits for `none` and unparsable plans, which loosens the cap and breaks D5's claim that "every … landing … result stays what it is today".
- Giving the `none` row a match-everything pattern does not fix it. That pattern would join "the union of every row's patterns" and make every path a test file for a recipe with no plan. Today `IsAnyLanguageTestFile` covers only go and csharp (`reviewclass.go:112-119`).
- The record has to state that a row with no test-file patterns reads every path as a test file on the plan's-row path, and that such a row adds nothing to the union.

**LOW: F3's reading ties the merge overlap to the gate extras kind.**
- Changed text: D5 sub-bullet "the merge record's overlap counts package directories by the source extensions of the rows whose gate extras kind is `go`".
- D3 defines the gate extras kind as "the guard step, `//lym:only` markers, green carry-over and the tmux prebuild". None of those is a Go package boundary.
- Case: a future row that reuses the `go` gate extras kind for its guard step would silently join the merge overlap's package count, with nothing in D3 to warn the writer.
- The result is the same today, since only the go row sets `go`. The review offered this as one of two choices, and the other (behind the gate extras kind's registry in D3) does not have this coupling.

No other proposal produced a case:
- F7 and F9: no shipped row shares a source extension, and every listed extension is lowercase letters after its dot.
- F2's lists reproduce `rows.go:311` and `fixcap.go:23-26` exactly.
- F6's glyph-alphabet rows yield `.go` and `.cs`, matching `citations.go:197` as it is today.

Throwaway repositories created: none.

Tool calls:
- Grep of `IsTestFile` and `IsAnyLanguageTestFile` in `internal/planparser`: my context held only the review's citation of `IsAnyLanguageTestFile`, not either function's body.
- Read of the `testFileMatchers` declaration in `internal/planparser/reviewclass.go`: I needed its keys and the "none has no matcher" rule, which my context lacked.
