---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: "lens:code-correctness"
    location: internal/planglyph/languagemismatch.go#languageMismatchFindings
    summary: "A go plan that creates a new Go file by path and edits a file of another language is refused with a blocking plan-language-mismatch, so a valid two-language plan does not pass under the language `go`."
    fix: "In the target loop of languageMismatchFindings, before the `continue` of the `IsHandleRef(target) || createTargets[target]` branch, set evidence.ownSeen to true when the target is a file path (the `file, isPath` pair PathEntryPath already returned) whose extension's row, by plan.Languages().RowOfSourceExtension(path.Ext(file)), is the plan's own row. Do not call evidence.note there for a created file of another row, since that would report a plan the pure half already refuses a second time. Say in the function's doc comment that a created file of the plan's own row is evidence of its language. Extend the table of TestGlyphChain_CSharp in internal/planglyph/glyphchain_test.go with one row, language go, that creates a Go file by path on one card and edits csharp/Renderer.cs on the next, and expects no finding."
  - id: F2
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: internal/planparser/reflanguage.go#selfReadings
    summary: "A self glyph is never read in the language its card's files show, so a C# namespace or a Python module such as `Glyphchain.Sharp#` in a go plan is read as a disk path and refused as path-missing."
    fix: "Let selfReadings also take the plan. For a unit that holds a dot and no slash, append to the plan's own reading one reading per row in plan.refs.beside[ref] whose units are no paths (spellsUnitsAsPaths is false) and whose alphabet parses the ref, skipping an alphabet already read; keep the plan's own reading first. In checkPathMissing (internal/planparser/validate.go), skip a self glyph when any of its RefReadings has no UnitPath. In selfGlyphsHold (internal/planglyph/scope.go), collect every reading of each self glyph target, and accept an id when any reading of it is held. The cost is that a missing root file such as `README.md#`, on a card that also names a C# or Python file, goes unreported, as it already does in a plan whose own language is C#. Update the doc comments of RefReadings and selfReadings, and the member rules under `## The shape classifier` in contracts/specs/loom-plan-spec.md. Add one row to the path-missing cases in internal/planparser/validate_test.go: a go plan whose card names src/Foo.cs and `Glyphchain.Sharp#`, with src/Foo.cs on disk, stays silent."
  - id: F3
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: internal/planparser/reflanguage.go#sourceFileRow
    summary: "A slash-free dotted unit that ends in a source extension, such as the Python module member `app.rs#load`, is read as a source file of that extension's language alone, so a plan of Python alone changes its result."
    fix: "Stop treating a member ref (one with text after the `#`) as naming a source file when its unit has no slash, the plan's own alphabet spells units as dotted names (spellsUnitsAsPaths of the plan's row is false) and that alphabet parses the ref, unless some card also names the unit itself as a path or self glyph. Apply the one rule at all three callers of sourceFileRow: readRefLanguages, RefReadings and otherAlphabetsHint. RefReadings then falls through to memberAlphabets for such a ref. Leave slashed units and self glyphs as they are. isGoFile reads a unit's extension on its own, and checkHandleMalformed calls it on a handle's unit, so give a handle such as `plan:app.go#run` in a Python plan the same rule there. Add one assertion to TestPlanLanguage_NamesARowByItsNameOrItsGlyphAlphabet in internal/planparser/planlanguage_test.go: in a python plan, ParseRef of `app.rs#load` answers the python alphabet."
  - id: F4
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: internal/planglyph/resign.go#nameResigns
    summary: "A re-sign arrow is named only under the ref's first reading, so on a card that names files of two languages a valid arrow can be refused as resign-head-mismatch, depending on the plan's own language."
    fix: "In nameResigns, take the arrow's readings from planparser.RefReadings instead of planparser.ParseRef, build one declaration per member reading, name them all in the one nameDeclarations batch, and keep for each arrow the first reading whose codeOf(reading.Lang).resignAccepted holds. When none is accepted, report resignHeadMismatch for the first reading, as today. Keep the echo check per declaration. Extend TestGlyphChain_ResignScenarios in internal/planglyph/glyphchain_test.go with a python plan whose one card names a .py file and csharp/Renderer.cs and re-signs `Glyphchain.Sharp#Renderer.Title` with a C# property head, expecting no finding. Unverified: that quarry refuses the C# head under the Python alphabet, which I read from the code and did not run."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: "lens:code-correctness"
    location: internal/shellguard/foreignscript.go#knowsEveryLanguage
    summary: "One tier whose scoper is `none` now lifts the whole foreign-script guard: a go hub with such a tier refused perl, ruby, php and node to its run sessions before this diff, and refuses none of them now."
    fix: "The run's parent chooses between two behaviours, since the entry asks only that a run may start the interpreters of each hub language. (a) Accept it: a `none` row stands for a language the table does not know, as docs/languages.md now says, so its interpreters cannot be told apart from foreign ones; the code stays as it is. (b) Keep the guard as before for a hub whose gate.scoper row lists source extensions: a tier's row without source extensions then adds no interpreter and lifts nothing, and only a hub whose own row lists none has no guard. For (b), change knowsEveryLanguage to judge hub[0], the row of gate.scoper, and change its doc comment, the Rows doc in internal/shellguard/rows.go, internal/shellguard/doc.go, docs/languages.md, docs/overview.md, the hub {sampleLanguage, noneLanguage} in internal/shellguard/rows_integration_test.go and the comments on the hub's languages in internal/shuttleengine/config.go and both engines with it. Under (b) the result depends on which row gate.scoper names, which the operator decision argues against. Either way, a tier scoper that names no row, in a gate config that does not load, gives the zero row and lifts the guard too; settle that case with the same choice."
  - id: F6
    severity: MEDIUM
    class: scope
    origin: "lens:code-scope"
    location: internal/machinecli/setup.go#hubSetupNeeds
    summary: "No test covers the machine setup report over the rows of the language table, and none calls hubSetupNeeds, so a return to reading gate.scoper alone would pass every test; the entry asks for a test over every row."
    fix: "Add a tier1 test in internal/machinecli, in a new file setup_integration_test.go, since no test there covers this function. Build a hub with hubforge.CopyHub(t, hubforge.Shape{Anchor: \".\"}), as sweep_integration_test.go does. Write its gate config so that gate.scoper names the first name of langtable.Shipped().Names() and one tier names each other row, then check that hubSetupNeeds(h.Path) returns every name in Languages. Read the names from the table, so a new row is covered with no edit. cmd/lym/hubfacts_integration_test.go shows the write of a gate key through configengine.Set with fabricengine.ConfigDirs(h.Location), gateslot.ConfigSpec() and configengine.LayerDefault. Unverified: which key and value form that call takes for a whole tier entry; internal/gateslot/config_test.go checkEveryRowBeside shows the tier fields that load."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/shellguard/rows.go#pythonRefusal
    summary: "The Python refusal agents read, the deny_python comment in the shuttle template and the lym config help still say the foreign-script guard follows gate.scoper alone, which is false for a go hub with a python tier."
    fix: "In pythonRefusal, replace the condition `in a hub whose gate.scoper names a row, other than python, that lists source extensions` with one over the hub's languages, such as `in a hub whose language rows all list source extensions and none is python`, the wording docs/overview.md already carries. The text may hold no quote or backslash, which init checks. Make the same change in the deny_python comment of internal/shuttleengine/template.yaml, and in internal/configcli/configcli.go change `bar non-python source scopers` to name hubs whose languages all list source extensions and hold no python. If F5 changes the rule, word all three for the rule it settles. Unverified: whether a length limit applies to the config help text."
  - id: F8
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: contracts/stencils/loom/loom-fragment-run-limits.md:45
    summary: "The run-limits stencil tells agents a helper may be written only in the repository's one language and that the guard refuses every other language's interpreters, which contradicts the guard in a hub of several languages."
    fix: "In the bullet `A script in another language, or a read of lym's records`, write `a helper in a language of its repository`, and state the guard's rule over the hub's languages: on a hub whose languages all list source file extensions, the shell guard refuses a run session the interpreters of every language that is none of them. Keep the example of a Python script in a Go repository and the rest of the bullet. If F5 changes the rule, word the sentence for the rule it settles."
  - id: F9
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: internal/planparser/reflanguage.go#RefReadings
    summary: "A ref that no language of the plan can read is reported in the plan's own language even when its card names only files of another, so a malformed C# handle in a go plan gets Go's naming failure and not the C# way forward."
    fix: "In the error branch of RefReadings, return the error readIn gave, which is the first tried alphabet's, when plan.refs.beside[ref] holds a row and none of them is the plan's own; otherwise keep the plan's own alphabet's error, as today. createHandleReadings in internal/planglyph/handle.go already picks its way forward by the parse error's language and needs no change. Update the comment above the glyph.Parse call."
  - id: F10
    severity: LOW
    class: design
    origin: handler
    location: internal/planparser/validate.go#checkLanguageMismatch
    summary: "When a plan's file targets are of two or more languages other than its own, plan-language-mismatch says they are of the first one only, which is false and depends on the order the cards name them."
    fix: "In checkLanguageMismatch, build the detail from every row of otherRows: list each row's name and source extensions, and say to set `language:` to the glyph alphabet of any one of them. Do the same over `foreign` in languageMismatchFindings of internal/planglyph/languagemismatch.go, listing each row once, since a row can stand in both evidence.resolved and evidence.named. With one row the text stays as it is."
  - id: F11
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: docs/overview.md:1072
    summary: "Two passages of the overview still describe one hub language: the Codex paragraph gives the old condition for the foreign-script row, against lines 984-985 of the same file, and the internal/lenses entry says a hub picks one language layer."
    fix: "At line 1073, say the row is installed when the hub's language rows all list source extensions, as lines 984-985 do. At line 403, change `with the language layer a hub picks laid over it` to `with the language layers a hub picks laid over it`. If F5 changes the guard's rule, word line 1073 for the rule it settles."
  - id: F12
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/loomcli/landingdeps.go#fixerTestFileMatcher
    summary: "Four comments still describe the single-language reads this diff replaced."
    fix: "In the doc of fixerTestFileMatcher, say that on a recipe with a Plan-Write row a source file is judged by its own language's row and any other file by the row of the live plan's language. In internal/reedengine/geometry.go:68, change `the hub's language row` to `the hub's language rows`. In internal/languageconfig/doc.go:44-45, say the row refuses Python in a hub whose language rows all list source extensions and none is python. In internal/shellguard/rows.go:37, change `its repository's own language` to `a language of its repository`."
  - id: F13
    severity: NIT
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/planparser/targetdirs.go:334
    summary: "Comments in the plan packages still say the plan's one language decides whether a glyph parses, while every language of the plan is now tried."
    fix: "Change `the plan's language cannot parse` to `no language of the plan can parse` in internal/planparser/targetdirs.go:334 and 375, the gateUnparsedGlyph comment in internal/planparser/shape.go, internal/batcher/doc.go:78 and internal/batcher/dag.go:49 and 257. In internal/planglyph/scope.go:194 write `no glyph of any language of the plan`, and in internal/planglyph/donecheck.go:179 and 212 write `in any alphabet of the plan's languages`. In the doc of checkGlyphMalformed in internal/planparser/validate.go, say the hint also names the way of naming the source file on the card."
---

# Code review, round 1

The diff makes each of the five places read every language of the hub.
The guard, session settings, cache trim, lens sets and member refs each have a test that goes over the table's rows.
One ordinary plan over two languages is still refused, which is what the entry set out to end, so the verdict is `BLOCKING`.

I ran `lym gate test` on eleven of the changed packages.
Tier 0 passed on the reviewed tree: 2636 passed, 0 failed, 15 skipped.
Those packages are `planparser`, `planglyph`, `shellguard`, `gateslot`, `lenses`, `buildcache`, `machinesetup`, `machinecli`, `batcher`, `configengine` and `hubgeom`.
I ran no tier above 0.
The failing cases below are traced through the code; none was reproduced by a run.

### [BLOCKING] A go plan that creates a Go file by path is refused beside another language's file
**Location:** `internal/planglyph/languagemismatch.go#languageMismatchFindings`
**Issue:** Take `language: go`, a card with `Create: internal/x/new.go` and a card with `Edit: csharp/Renderer.cs`.
The created path is in `createTargets`, so the loop sets `nonPathTarget` and continues before it notes the file, and `ownSeen` stays false.
The `.cs` path is noted as named, and `nonPathTarget` then makes it count as foreign.
The plan gets a blocking `plan-language-mismatch` that says its targets resolve into dotnet files only.
The pure half, `checkLanguageMismatch`, counts the same created file as the plan's own and stays silent.
The branch is older than the diff.
The entry asks that a plan over two languages needs no `language: none`, whichever language is named, and the diff removed `none` from this message, so the only advice left is wrong for this plan.
The existing rows of `TestGlyphChain_CSharp` cover a created Go handle and an edited Go path, never a created Go path.

### [MEDIUM] A namespace or module self glyph is read as a path outside its own language's plan
**Location:** `internal/planparser/reflanguage.go#selfReadings`
**Issue:** In a go plan, `Glyphchain.Sharp#` parses in the Go unit alphabet, so `diskPathForRef` returns the path `Glyphchain.Sharp` and `checkPathMissing` reports it, even when the card names a `.cs` file.
`app.core#` beside `app/core.py` fails the same way.
`contracts/specs/loom-plan-csharp-spec.md` says a slash-free self glyph names a namespace, never a path, and that its rules hold for the C# refs of a plan in another language.
In a C# plan, a Python module self glyph is read as C#, so `selfGlyphsHold` compares it with a Python member and answers false.

### [MEDIUM] A dotted unit that ends in a source extension is taken for a source file
**Location:** `internal/planparser/reflanguage.go#sourceFileRow`
**Issue:** `path.Ext("app.rs")` is `.rs`, so in a plan of Python alone the member `app.rs#load`, in the module `app/rs.py`, is read only as Rust.
`app.ts#load`, `app.cs#load` and `app.go#run` are misread the same way, and the last one also turns on the checks that read Go code.
`RefReadings` returns before it tries the plan's own alphabet, which accepts all four.
The commit message of 99412d148 says a plan of one language keeps its checks unchanged, and `loom-plan-spec.md` says a slash-free dotted unit is read first in a language whose units are no paths.

### [MEDIUM] A re-sign arrow is tried in one language only
**Location:** `internal/planglyph/resign.go#nameResigns`
**Issue:** A `Create` handle is named under each reading until one fits its head, through `declarationNamed`; a re-sign arrow is named under `ParseRef`'s first reading alone.
In a `language: python` plan, a card that names a `.py` file and `Cart.cs` puts Python first in `memberAlphabets`.
`Acme.Shop#Cart.Total` parses as Python, so its C# head is named as Python.
The same card under `language: csharp` is read as C#, so the result depends on the language the plan names.

### [MEDIUM] A `none` tier lifts the foreign-script guard for the whole hub
**Location:** `internal/shellguard/foreignscript.go#knowsEveryLanguage`
**Issue:** Before the diff the guard followed the row of `gate.scoper`, so a go hub kept it whatever its tiers named.
Now one tier with `scoper: none` removes it, and the run sessions of that hub may call every interpreter; Python stays under `shuttle.deny_python`.
The code comment and `docs/languages.md` state this as intended.
The entry asks only to allow the interpreters of each hub language, so the wider opening is a choice for the run's parent.

### [MEDIUM] The machine setup report has no test over the table's rows
**Location:** `internal/machinecli/setup.go#hubSetupNeeds`
**Issue:** The entry asks for a test that goes over every row of the table.
`TestReport` sets `HubNeeds.Languages` by hand over a made-up table, and `TestSetup_ExitsNonZeroWhileAnItemIsMissing` runs over a machine with no hub.
`hubSetupNeeds` is the one place where this report reads the hub's languages, and no test calls it.

### [MEDIUM] Three texts state the old Python rule
**Location:** `internal/shellguard/rows.go#pythonRefusal`
**Issue:** The refusal says a run session stays refused Python "in a hub whose gate.scoper names a row, other than python, that lists source extensions".
In a hub with `scoper: go` and a `python` tier, turning `shuttle.deny_python` off now does allow Python.
An agent that reads the refusal is told it does not.
The `deny_python` comment in `internal/shuttleengine/template.yaml` and the help in `internal/configcli/configcli.go` say the same.

### [LOW] The run-limits stencil states a one-language rule
**Location:** `contracts/stencils/loom/loom-fragment-run-limits.md:45`
**Issue:** It allows "a helper in its repository's own language" and says the guard refuses "the interpreters of every other language".
The guard's own steer now says "a language this repository is written in", so an agent in a Go and Python hub gets two different rules.

### [LOW] An unreadable ref is reported in the plan's language, not its card's
**Location:** `internal/planparser/reflanguage.go#RefReadings`
**Issue:** In a go plan whose card names `Cart.cs`, the handle `plan:Acme.Shop#Cart.Paint(Int32 x)` fails every alphabet, and the error returned is Go's.
`createHandleReadings` then names the C# head as Go, so the finding lacks the C# spelling a C# plan would show.

### [LOW] The language mismatch names one language where the files are of several
**Location:** `internal/planparser/validate.go#checkLanguageMismatch`
**Issue:** A go plan whose targets are `a.py` and `B.cs` is told its files are "python (.py) files only", or the C# equivalent when the cards name them in the other order.
`otherRows[0]` picks the first, and `foreign[0]` does the same in the resolve half.
The refusal itself is right, since the plan names no Go.

### [LOW] Two overview passages describe one hub language
**Location:** `docs/overview.md:1072`
**Issue:** The Codex paragraph says the row is installed "when the hub's gate config names a language row that lists source extensions", while lines 984-985 give the rule over all the hub's rows.
Line 403 still says "the language layer a hub picks", though `lens_set` may now list several.

### [LOW] Four comments describe single-language reads
**Location:** `internal/loomcli/landingdeps.go#fixerTestFileMatcher`
**Issue:** The doc says the matcher takes "a test file of the language row of the live plan", but `Plan.IsTestFile` now judges a source file by its own row.
`internal/reedengine/geometry.go:68`, `internal/languageconfig/doc.go:44` and `internal/shellguard/rows.go:37` also name one row or one language.

### [NIT] Comments say the plan's one language parses a glyph
**Location:** `internal/planparser/targetdirs.go:334`
**Issue:** `ParseRef` now tries every language of the plan.
The comments the finding's `fix` lists still name the plan's own language or alphabet.

## Rejected

- `lens:code-affected-set` F9, the `lenses` row of `pattern/PATTERN-leaf-packages.md`: the table's column takes a rule or a reason, the row states its rule, and the rule still holds.
- `lens:code-correctness` F5, its misspelled tier scoper as a defect of its own: a misspelled `gate.scoper` already gave the zero row and no guard before the diff, so the case is part of the choice in F5 here.

## Focus

- **Any combination of rows:** the guard, cache trim and setup report give the same set whatever the order.
  When two rows set one session variable the earlier language wins, which is documented; only the `typescript` row has settings today.
  Plan refs depend on the plan's own language in F2 and F4.
- **Names no language:** the remaining choices go through a row's plan kind or its glyph alphabet.
  The Go branches read the Go plan kind or quarry's Go path alphabet, which `PATTERN-language-table` allows.
- **Proof by test:** only the machine setup report lacks a test over the rows (F6).
- **`reflanguage.go` and its consumers:** F2, F3, F4 and F9.
  Under `language: none`, `RefReadings` returns the no-alphabet error first, as before.
- **Checks once gated on the plan's language:** they judge each ref by its own language, apart from F1 and F4; F3 is the one change I found for a plan of a single language.
- **`lens_set`:** a single name, a list, an empty list and duplicates read as documented, and an unknown or empty name in a list is refused.
- **Shell guard:** the Python row is in every launch on both engines, whatever the hub's languages; F5 holds the one opening for languages the hub does not have.
- **Remaining single-language reads:** `HubLanguage` in `internal/loomcli/wiring.go` serves the parts gate.
  There `CheckExportName` reads the plan's language for two name checks only, and `loom-parts-spec.md` documents that, so I raise nothing.
- **Specs and docs:** F7, F8 and F11.
