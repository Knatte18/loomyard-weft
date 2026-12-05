```yaml
lens: interactions
outcome: reported
```

Task: review the decision record's decisions pairwise for interactions (interactions lens).

**Pairs checked**
- D1 × D3: the table refuses kinds a concern doesn't declare, and D3 declares the closed kind sets in the table. Held.
- D1 × D8: a plan language may be a row name or a glyph alphabet name, and the glyph name is quarry's spelling. Held for today's rows, though nothing stops a future row name colliding with another row's glyph name (LOW, below).
- D2 × D4: no counter in the row, and counters stay at tier level. Held.
- D2/D5 × D7, the `none` row's farm language: broken (finding 1).
- D3 × D5, the dotnet-only gatecli lines moving into the `dotnet-projects` scope kind: mostly held. `closing.go`'s `dotnet restore` line is about the shared build, not scope (LOW).
- D2 × D5, farm run settings as data: broken for .NET (finding 5).
- D5 shell guard pattern × D2 file groups: broken (finding 3).
- D5 commentlint marker × D5 "results unchanged": broken (finding 4).
- D5 plan test-file patterns × D5 "results unchanged": broken (finding 4).
- D6 scan × D5/D1 row names: broken (finding 2).
- D9 × D3 (`python-checkout` and `uv-lock` add kinds to the closed sets): held. D10 tells an implementer where a new kind goes.
- D9 × D4 (pytest-counter stays as written): held.
- D10 glossary × D5: D10's glossary line says "Never: scoper row", while D5 keeps `gateslot.ScoperRow` as a possible view (LOW).
- D3 criterion (extra test row) × D1 (an unknown plan language is refused): consumers must see a table that is not the shipped one. That needs an injection seam that PATTERN-test-only-code limits, and the record says nothing about it (LOW).
- D3 fmt refusal × D5 "existing tests unchanged": held, though the record doesn't say what fmt does for a file whose extension matches no row (LOW).
- D1 `gate.farm.toolchains` names rows that have a farm block × today's values (`go`, `dotnet`): held.

**Findings**

1. **MEDIUM — D2, D5, D7: the `none` row's farm language.** Today `none` has `FarmLanguage: farmwire.LanguageGo`, so a `none` hub's tiers run on the farm as Go. D5's criterion pins that value. Under D2, a row carries its own farm block or none, and D7 says the server runs exactly the rows that have a farm block.
   - If `none` gets a block, the server and `farmwire.Languages` gain a language named "none".
   - If it has no block, a `none` hub's runs stay local, which changes today's behaviour.
   - Fix: the row names which row's farm block it uses (`none` → `go`), and D7 and D5 say that only rows owning a block are farm languages.

2. **MEDIUM — D6 × D1/D5: the literal scan fires on unrelated code.** D6 flags any row name used as a string literal, and the row names include `"go"` and `"none"`.
   - `"none"` is an ordinary literal in unrelated config values and reasons (for example `bindLanguageNone` in runplan, fan and autonomy values).
   - `"go"` is the program name lym's own tooling execs.
   - The criterion "passes on the tree this task leaves" then needs an exempt set covering most of the tree, which defeats the scan.
   - Fix: scan for source extensions and build-config names only, or for row names only in places where they are compared with a language value.

3. **MEDIUM — D5, shell guard × D2.** D5 builds the guard's source-file pattern only from the rows' source extensions and build-config names. Today's pattern also covers `.md`, `.ya?ml`, `.toml`, `.sh`, `.ps1`, `.mod` and `.sum`, which belong to no language row. Built from the rows alone, the guard stops refusing shell edits of those files, which breaks D5's promise that results don't change.
   - Fix: the guard keeps its language-neutral part and adds the rows' extensions to it.
   - Also unaddressed: the guard's python-launch exemption (`py` / `uv run`, around line 847 of `internal/shellguard/rows.go`) is a language literal D6 would flag.

4. **MEDIUM — D2/D5: new row data changes results for python and dotnet hubs.**
   - Commentlint checks only `.go` files today (`internal/commentlint/diff.go`, lines 46 and 64). If it takes "the marker from the row of the file's extension", it starts linting `.cs` (`//`) and `.py` (`#`) comments, which contradicts "results unchanged for dotnet and python".
   - The python row would hold test-file patterns (`test_*.py`) that the plan's matcher map lacks today. `planparser.IsAnyLanguageTestFile`, called from `internal/loomcli/landingdeps.go`, loops over every language's matcher, so it would start matching python test paths in every hub. That changes landing behaviour in hubs that aren't python hubs.
   - Fix: D2 marks which file facts are opt-in per consumer (for example, commentlint runs only for rows that name a marker, and today only `go` does), or D5 says these changes are intended.

5. **LOW — D2 × D5: .NET run settings aren't pure data.** The .NET `runSettings` derives `DOTNET_ROOT` by resolving symlinks of the toolchain program at run time. That is code, and D3 lists no kind for it, so placeholders alone can't keep .NET farm runs unchanged.
   - Fix: a toolchain or farm-settings kind entry carries that derivation.

6. **LOW — D1 × D8: plan language aliasing.** Resolving "row name or glyph alphabet name" is ambiguous once a row's glyph name equals another row's name. The table parser should refuse that collision.

7. **LOW — D10 × D5: naming conflict.** The glossary line forbids "scoper row", while D5 lets `gateslot.ScoperRow` remain as a view.

Tool calls:
- Grepped for callers of `IsAnyLanguageTestFile` / `IsTestFile` and for commentlint's `.go` gate. My context had only the subagent's one-line summary of commentlint and didn't show who calls the matcher.
