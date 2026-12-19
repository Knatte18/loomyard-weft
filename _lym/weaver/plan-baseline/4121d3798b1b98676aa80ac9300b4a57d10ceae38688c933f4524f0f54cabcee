# Card 10 — planglyph-rig

**Create:**
- `plan:internal/planglyph#copyChainFixture` -> `func copyChainFixture(t *testing.T, name string) string`

**Delete:**
- `internal/planglyph#copyPythonChainFixture`
- `internal/planglyph#copyRustChainFixture`
- `internal/planglyph#copyTypeScriptChainFixture`

**Edit:**
- `internal/planglyph#copyGlyphChainFixture`
- `internal/planglyph#newGlyphChainRepo`
- `internal/planglyph#TestGlyphChain_Python`
- `internal/planglyph#TestGlyphChain_Rust`
- `internal/planglyph#TestGlyphChain_TypeScript`
- `internal/planglyph#TestGlyphChain_FileOnly`

**Uses:**
- `internal/planglyph/doc.go`

**Intent:** Give `internal/planglyph`'s tests one fixture copier, which the one real-git rig builds on (D3).

`copyChainFixture` copies `testdata/<name>` into a fresh `t.TempDir()` with `os.CopyFS` and returns the copy's root.
It lives in `glyphchain_helper_test.go`, which is `untagged`, beside `copyGlyphChainFixture`.
`copyGlyphChainFixture` becomes `copyChainFixture(t, "glyphchain")`, so its many callers stay as they are.
The three per-language copiers go, and their callers call `copyChainFixture` with `"pythonchain"`, `"rustchain"` or `"typescriptchain"`:
`TestGlyphChain_Python` and `TestGlyphChain_FileOnly` the first, `TestGlyphChain_Rust` the second, `TestGlyphChain_TypeScript` the third.
`newGlyphChainRepo`, the real-git rig the `tier1` flows build on, takes its copy of `testdata/glyphchain` through `copyChainFixture` in place of its own inline `os.CopyFS`, and keeps the git setup it gets from `newDeltaFixtureRepo`.
No test changes what it asserts, and no test is removed.
The card widens no test's work; it adds 0 seconds to one `tier0` run.

**ImpactSummary:** Test-only: three duplicate copiers fold into one, with four tier0 callers and the tier1 rig retargeted; production code and other packages are untouched.
