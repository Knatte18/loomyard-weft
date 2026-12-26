```yaml
lens: code-correctness
outcome: reported
```

Task: run every function, branch and error path the diff changes on concrete input (lens code-correctness). I ran no tests. Every case is traced by hand through the code.

**List: function or branch, case, result**

*Hub languages*
- `HubLanguageRows`: one language, several, and a name that is no row. Correct.
- `LoadLaunchGuards`, fallback branch: absent `tiers`, `tiers` that is no mapping. Correct.
- `LoadLaunchGuards`, fallback branch: a tier scoper that names no row. Wrong (F5).
- `knowsEveryLanguage` and `foreignScriptInterpreters`: nil, `{go, python}`, an all-rows hub. Correct.
- The same with `{go, none}`: loosens the guard (F5).
- `sessionEnv`: nil settings, two rows giving one name (the earlier wins), an env value over a row's. Correct.
- `buildcache.Trim`: a `none` row, the zero row, two rows of one kind, a failed first trim. Correct.
- `cacheTrimLine` and `hubCacheTrim`: empty line with an error, line with an error. Correct.
- `machinesetup.Report`: a language that is also a toolchain. Correct.

*`lens_set`*
- `selectionOf` and `selectionOfPair`: null, `""`, `[]`, `[go, go]`, `[""]`, `[go`, a mapping. Correct.
- `overlayTemplate`, `overlayDocument`, `Provenance`: nothing picked, one name, a list, an unknown name. Correct.
- `worktreeSelectorOther`: `go` against `[go]` counts as other. Consistent with their different meaning.
- `composeLensSets` and `composeLens`: a list of one, two layers defining one lens, a lens the base lacks, a fan two layers append to. Correct.
- `LensSet.UnmarshalYAML`: null, `""`, scalar, list. Correct.

*Plan refs*
- `sourceFileRow` and `RefReadings`: `src/a.py`, `web/a.ts#f`, `x/a.go#F`. Correct.
- The same with a slash-free dotted module such as `app.rs#load`: wrong (F1).
- `memberAlphabets`: slashed units, a card naming one language. Correct.
- The same with a slash-free unit on a card naming two languages: the first reading may be the wrong one (F2).
- `selfReadings`: a path in any plan. Correct.
- The same with a dotted module of another language than the plan's: wrong (F4).
- `RefReadings`, error branch: the plan's own alphabet words the error. This misreports the language (F6).
- `readRefLanguages`: no cards, plain paths, handles; a view that drops cards keeps `refs`. Correct.
- `namesGoCode`, `RefNamesGoCode`, `isGoFile`: file, directory self glyph, unparsable ref, `none`. Correct.
- `refUnit`, `RefScope`, `CardTargetPaths`, `targetDir`: `_test` units, files, `none`. Correct.
- `TargetHolds`: a C# member in a Python plan compares equal by unit, owner and name. Correct.
- `GoPackageCounterpart`, `IsTestFile`, `isSourceTarget`, `checkHandleMalformed`, `checkRenameLeavesTest`. Correct.
- `ResignsMember` and `RebindResigns`: a Go arrow whose minted id is its target rebinds nothing. Correct.

*`planglyph`*
- `declarationNamed`: one reading, the second reading names the head, none does. Correct.
- `createHandleReadings`: a rejected body of another language. Misreports (F6).
- `nameResigns`: uses only the first reading. Wrong (F2).
- `languageMismatchFindings`: a plan of another own kind, a Go handle, a Go member. Correct.
- The same with a Go file created by path: wrong (F3).
- `resolveVerdict`, `partitionedAnswers`, `coverageSubjects`: empty candidates, candidates of mixed languages. Correct.
- `selfGlyphsHold`: a Python module self glyph in another language's plan. Wrong (F4).
- `codeDir`: a Python member, a Go directory. Correct.

**Findings**

**F1. MEDIUM, design. `internal/planparser/reflanguage.go`, `sourceFileRow` and `RefReadings`**
- **Summary:** a slash-free dotted unit whose last segment equals a source extension is taken for a source file and read in that file's language alone.
- **Case:** in a plan of Python alone, `app.rs#load` (module `app/rs.py`) has `path.Ext` `.rs`, so it is read only as Rust. `app.cs#load` is read as C#, and `app.ts#load` as TypeScript.
- **Effect:** the plan's own alphabet is never tried. `GoToolchain`, re-sign naming and handle naming then use the wrong language. This also changes the result of a single-language plan, and it goes against the spec line that a slash-free dotted unit is read first in a language whose units are no paths.
- **Evidence:** `reflanguage.go`, `sourceFileRow` (`path.Ext(unit)`) and the early return in `RefReadings` before `memberAlphabets`. Quarry's `checkPythonUnit` accepts `app.rs`.
- **Fix direction:** treat a slash-free unit as a file only when no language of the plan with pathless units can read it.

**F2. MEDIUM, design. `internal/planglyph/resign.go`, `nameResigns`**
- **Summary:** a re-sign arrow is named only under the first reading, while a `Create` handle tries every reading against its head.
- **Case:** a `language: python` plan has a card naming both `a.py` and `Cart.cs`. It re-signs `Acme.Shop#Cart.Total` with the head `public long Total { get; }`.
- **Effect:** `memberAlphabets` puts the plan's own row first when the card names a file of it. Python parses the ref, so the C# head is named as Python and fails. The result is a blocking `resign-head-mismatch` with Python's way forward. The same plan under `language: csharp` passes, so the result depends on the plan's language. A slash-free Go unit such as `tools#Run` beside a Python file fails the same way.
- **Evidence:** `resign.go:47` (`ParseRef`) against `handle.go` `declarationNamed`; the own-row-first branch in `reflanguage.go` `memberAlphabets`.

**F3. MEDIUM, design. `internal/planglyph/languagemismatch.go`, `languageMismatchFindings`**
- **Summary:** a Go plan that creates a new Go file by path and edits a file of another language is refused as holding only the other language.
- **Case:** `language: go`, `Create: internal/x/new.go`, `Edit: csharp/Renderer.cs`.
- **Effect:** the `Create` target sets `nonPathTarget` and is skipped before `evidence.note`, so `ownSeen` stays false. The `.cs` path then counts as foreign, and the plan gets a blocking `plan-language-mismatch` saying its targets resolve into dotnet files only. The pure half counts the same Go file as the plan's own. The branch is older than this diff, but the goal is that a plan over two languages passes. The diff also removed the message's `none` way out for such a plan.
- **Evidence:** `languagemismatch.go`, the target loop (`createTargets[target]` then `continue`); `planparser/validate.go` `checkLanguageMismatch` sets `ownFiles`. The existing test row covers only a `Create` handle with a Go head, never a created path.

**F4. MEDIUM, design. `internal/planparser/reflanguage.go`, `selfReadings`**
- **Summary:** a self glyph is read in the plan's own alphabet or as a path, never in the language its card's files show.
- **Case:** a Go plan's card names `app/core.py` and the module `app.core#`.
- **Effect:** `app.core#` parses as a Go path, so `diskPathForRef` hands `path-missing` the nonexistent path `app.core`. Under `language: python` the same ref passes. In a C# plan it parses as C#, so `selfGlyphsHold` compares it with a Python member and answers false. A commit inside that module then counts as uncovered.
- **Evidence:** `reflanguage.go` `selfReadings`; `shape.go` `diskPathForRef`; `scope.go` `selfGlyphsHold` (`self.Lang == member.Lang`); `alphabet.go` `noUnitHold`.

**F5. MEDIUM, design. `internal/shellguard/foreignscript.go`, `knowsEveryLanguage`, with `internal/gateslot/launchguards.go`**
- **Summary:** one tier whose scoper is `none`, or misspelled, drops the whole foreign-script row.
- **Case:** `scoper: go` with a tier of `scoper: none`. Before the diff such a hub refused perl, ruby, php, node and python to a run session; now it refuses none of them. In the fallback load, a tier with `scoper: pyhton` gives a zero row with the same effect.
- **Effect:** interpreters of languages the hub does not have become allowed. The `none` case is documented as intended, so the handler may weigh it as a choice. The misspelled tier is a guard that fails open on a broken config.
- **Evidence:** `foreignscript.go` `knowsEveryLanguage`; `launchguards.go` `tierScopers`; `language.go` `HubLanguageRows`, which discards the lookup result.

**F6. LOW, design. `internal/planparser/reflanguage.go`, `RefReadings` error branch, with `internal/planglyph/handle.go` `createHandleReadings`**
- **Summary:** a ref no language can read is reported in the plan's own language, even when its card names only files of another.
- **Case:** in a Go plan whose card names `Cart.cs`, the handle `plan:Acme.Shop#Cart.Paint(Int32 x)` fails the C# alphabet. The error returned is Go's, and Go has `namesRejectedBodies` set.
- **Effect:** the C# head is named as Go. The finding shows Go's failure, not C#'s way forward (`plan:<namespace>#<owner.member>` with canonical parameter types), which a C# plan gives.
- **Evidence:** `reflanguage.go`, the `glyph.Parse(own, ref)` after `readIn`; `handle.go` `createHandleReadings` (`codeOf(parseErr.Lang)`).

**Tool calls (3)**
1. `mappingAt` and `setOpenMapEntry` in `yamlengine`, and the `CheckLoad` calls in `configcli.go`: what a `lens_set.<name>` set does, now that the key is an open map. My context held only their callers. `configcli` loads the config before and after the write, so I raise nothing.
2. Quarry's file list and its name-failure reasons: which heads each alphabet can name. My context held only the glyph parsers. It did not settle whether C# can name a Go head, so I claim nothing about that.
3. `TierNumbers`, `tierKey`, `createTargetSet`, `mintedResignIDs`, `regionFiles`, `laterImportFindings` and the Go rows of `glyphchain_test.go`: callees and test coverage my context lacked.

I created no throwaway repository.
