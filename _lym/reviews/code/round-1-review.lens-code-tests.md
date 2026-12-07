```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that would fail if it broke, and flag narrow tests.

**Per critical behaviour, the test that pins it:**
- **Python Create method handle keeps its class owner.** Pinned by `TestGlyphChain_Python` row "a Create handle of a method canonicalizes to a method of its class…" (`glyphchain_python_test.go:95-99`). It asserts `plan:shapes.circle#Circle.perimeter` and a clean done-check.
- **Python method is never a Go interface method; the method rename keeps its `def` head under its class.** Pinned by `TestGlyphChain_Python` row "a method renames to the canonical handle in its class…" (`:130-135`).
- **Python re-sign named under its owner and accepted when the id is the target's.** Pinned by the row "a method re-signed with an arrow validates clean" (`:157-159`). The opposite case is pinned by "a method re-signed with a head that renames it is resign-head-mismatch at both gates" (`:160-165`).
- **A Python handle body the alphabet rejects is refused, not named as Go.** Pinned by the row "…is handle-name-failed and resolves nothing" (`:107-111`), which asserts exact finding sets without `create-new-unit`.
- **Every alphabet in the table has a registry entry.** Pinned by `TestAlphabetCodes_CoverEveryTableAlphabet` (`alphabet_test.go:153`) for presence of a key only; see F1.
- **Go and C# behaviour kept after moving the branches.** This covers interface-method detection, C# owner and qualifier naming, C# re-sign minting, collision and rebind. Pinned by the existing `TestGlyphChain_CSharp`, `TestGlyphChain_ResignScenarios`, `TestGlyphChain_FuncNamedInterfaceMethod` and `TestGlyphChain_PlanGate` (`glyphchain_test.go`). The diff did not loosen any of them.
- **A file-only (`none`) plan reaches no glyph path.** Pinned by `TestGlyphChain_FileOnly` (`glyphchain_fileonly_test.go:21`) through both gates, done-checks, drift and the scope guard.
- **A `none` plan seeds the C# and Python `--card` scopers from its paths.** A wrong seed narrows a test run wrongly and can land untested code. Pinned by the new rows in `TestCardCSharpSeeds` (`csharpseed_test.go:47-52`) and `TestCardPythonSeeds` (`pythonseed_test.go:30-35`).
- **Not critical, so no finding:** the nested-class owner chain, decorated and async heads, the wording of the rejected-handle way forward, and the `createHandleGlyph` panic path.

**Findings:**

F1 — **MEDIUM**, class `design`, location `internal/planglyph/alphabet_test.go:157-165`.
- **Summary:** the test checks only that an alphabet's key exists in `alphabetCodes`, never that its entry fills each function field.
- **Why it matters:** an alphabet added with a partial entry passes the test. It then panics with a nil-function call at its first lookup in a run, for example a missing `resignWay` or `interfaceMethod`. The board entry asks that "adding an alphabet without [its behaviour] fails the build's tests, not a run".
- **Evidence:** `alphabet.go:22-45` (struct of function fields), `alphabet.go:82-88` (`codeOf` checks only presence), `alphabet_test.go:162`.
- **Fix:** in the same loop, also assert that every function field of the entry is non-nil, plus `rejectedBodyWay` non-empty unless `namesRejectedBodies` is set.

No narrow-test finding:
- The new seed cases are rows in existing table tests.
- The `TestGlyphChain_FileOnly` subtests are the one broad chain test the board entry asks for.
- Its scope-guard rows could otherwise sit in `TestScopeGuard_FileLevelCoverage` (`scope_test.go:78`), but the board entry names the scope guard as part of that chain test.

Tool calls:
1. `grep` for `ScopeGuard(` in the non-chain planglyph tests: needed to tell whether the FileOnly scope-guard rows duplicate an existing language-parametrised test, which the manifest did not hold.
2. `sed` of `scope_test.go:75-125`: needed to read that test's rows and language field.

I created no throwaway repositories.
