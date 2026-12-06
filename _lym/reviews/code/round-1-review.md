---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/tierrun.go#needsPrebuiltLym
    summary: tierrun.go grows from 1089 to 1091 lines, past its PATTERN-file-length ratchet entry of 1089, and the ratchet test fails
    fix: "Bring internal/gatecli/tierrun.go back to 1089 lines or fewer. In the doc comment of needsPrebuiltLym, replace the two lines \"A command that takes no targets runs whole whatever the invocations' targets say, so it counts as using it.\" and \"So does any run under a scope kind that reads no Go test files, which cannot tell.\" with the one line \"A command that takes no targets, or a run under a scope kind that reads no Go test files, counts as using it.\" In the doc comment of runInvocations, drop the line \"It narrows them as narrowedSteps does.\" and keep the line before it. Then run lym gate test ./cmd/lym -- -run TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet and confirm tierrun.go no longer appears."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/loomcli/wiring.go#wire
    summary: wiring.go grows from 1668 to 1671 lines, past its PATTERN-file-length ratchet entry of 1668, and the ratchet test fails
    fix: "Bring internal/loomcli/wiring.go back to 1668 lines or fewer (it holds 1671). Verified saving of two lines: in wire, delete `var hubLanguage string` and `hubLanguage = gateCfg.Language().Name`, and set the Env field as `HubLanguage: gateCfg.Language().Name`. gateCfg stays in scope through the Env literal, gateslot.LoadConfig returns the zero Config with ErrConfigAbsent, and Language on the zero Config looks up an empty table and returns a row whose Name is empty, so the absent case still gives an empty HubLanguage. That reaches 1669. The third line is unverified: cut one more line from wire without breaking a comment past 120 characters, or move a self-contained block of wire into another loomcli file. Then run lym gate test ./cmd/lym -- -run TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet and confirm wiring.go no longer appears."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/loom-parts-spec.md:100
    summary: the handle-malformed row still says a file-unit export is refused under the plan format's default language, but the check now runs under the hub's language row and refuses a Go file unit only under the go plan kind
    fix: "In contracts/specs/loom-parts-spec.md, rewrite the middle cell of the `handle-malformed` row to: a `plan:` export with no unit, or, under a plan language of the go plan kind, with a Go file as its unit, judged as a part's Create declaration under the plan language the hub's language row names, or the plan format's absent language when the hub has no gate config."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/validateparts_test.go#TestValidatePartsCmd
    summary: no test fails if the hub language stops reaching the parts check from gate.yaml, which is the live path of the fixed bug; every NewPartsGate and Validate call in the tests passes an empty language
    fix: "Add a case to TestValidatePartsCmd in internal/loomcli/validateparts_test.go: a hub whose gate.yaml names a scoper of no go plan kind (python), and a parts file whose part exports `plan:internal/x/x.go#Thing`, expecting validate-parts to report no handle-malformed finding. Unverified: that the test's hub fixture can write a gate.yaml with a python scoper; it was not read. If it cannot, put the case where a hub's gate.yaml can be set and the verb, or the Parts-Write row's parts gate through shedrecipe, is driven."
  - id: F5
    severity: LOW
    class: design
    origin: handler
    location: internal/loomcli/validate.go:448
    summary: validate-parts loads gate.yaml a second time for the hub language, which wire already loaded and set as c.env.HubLanguage
    fix: "In the validate-parts RunE in internal/loomcli/validate.go, delete the added comment, the `var hubLanguage string` declaration and the whole gateslot.LoadConfig switch, and pass c.env.HubLanguage to partsparser.Validate. wire assigns c.env at internal/loomcli/wiring.go:935 with HubLanguage set from the same load, and the RunE already reads c.env.AnchorPath, c.env.WorktreeRoot and c.env.DecisionRecordPath from it. Drop the imports of errors and gateslot from validate.go only if nothing else in the file uses them."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/partsparser/check_test.go:68
    summary: "the row \"a Go file unit is judged under the go plan kind\" duplicates TestCheckExportName's \"a handle with a file as its unit\" and pins no language threading, since go and the absent language give the same result"
    fix: "Delete the row named \"a Go file unit is judged under the go plan kind\" from the TestCheck table in internal/partsparser/check_test.go. Keep the python row beside it, which alone shows the language reaching CheckExportName."
---

The diff carries each of the record's four sites behind its kind.
The parts export check now reads the hub's row, `targetDir` names Go only under the go plan kind, `classifyAmbiguity` reads no file without a Go-source flag, and the gate's tier-test reads run only under the go-packages scope kind.
The code-correctness and code-scope lenses found no defect, and I traced every `testRequest` builder (`cli.go`, `rungate.go`, red-first through `runTest`) to the one assignment in `run.go`.

What blocks is `PATTERN-file-length`: two ratcheted files grew.
I ran `lym gate test ./cmd/lym -- -run TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` on this tree, and it fails naming both files.
The rubric leaves a failing test to the verify gate, but the constraints section makes every violation of a listed constraint a BLOCKING finding and says a constraint wins a conflict, so both are raised here.

### [BLOCKING] tierrun.go grows past its file-length ratchet

**Location:** internal/gatecli/tierrun.go#needsPrebuiltLym

**Issue:** `cmd/lym/filelength_test.go` lists `internal/gatecli/tierrun.go` at 1089 lines. The file held 1089 at the base and holds 1091 now, from two doc-comment lines added in `needsPrebuiltLym` and `runInvocations`. A listed file may only shrink, and the ratchet test fails.

### [BLOCKING] wiring.go grows past its file-length ratchet

**Location:** internal/loomcli/wiring.go#wire

**Issue:** The ratchet lists `internal/loomcli/wiring.go` at 1668 lines. The diff adds `var hubLanguage string`, its assignment and the `HubLanguage` field, which takes it to 1671, and the ratchet test fails.

### [MEDIUM] The parts spec's handle-malformed row describes the old language rule

**Location:** contracts/specs/loom-parts-spec.md:100

**Issue:** The row says a `plan:` export with a file as its unit is refused under the plan format's default language. `CheckExportName` now judges the export under the language the caller passes, the hub's row, and refuses a `.go` file unit only under the go plan kind. The spec now contradicts the check it documents.

### [MEDIUM] No test catches the hub language failing to reach the parts check

**Location:** internal/loomcli/validateparts_test.go#TestValidatePartsCmd

**Issue:** The fixed bug was a `.go` file-unit export refused on every hub. The function-level rows in `TestCheckExportName` and `TestCheck` pin the language rule, but the language reaches the check from gate.yaml through `wiring.go`, `shedrecipe.Env.HubLanguage`, `entries_gate.go` and `NewPartsGate`, and through `validate.go` for the verb. Every test of `NewPartsGate` and `Validate` passes `""`, so dropping the language on either path brings the bug back with every test green.

### [LOW] validate-parts reloads gate.yaml for a value wire already holds

**Location:** internal/loomcli/validate.go:448

**Issue:** `wire` loads gate.yaml and sets `c.env.HubLanguage`. The validate-parts verb, which already reads its paths from `c.env`, loads the same config again and adds a refusal path of its own for a load error that `wire` already returns. That duplicates code and adds a second reader of the same fact.

### [LOW] A TestCheck row duplicates an existing exportname test

**Location:** internal/partsparser/check_test.go:68

**Issue:** The go-language row expects `handle-malformed` for a `.go` file unit. `TestCheckExportName`'s row "a handle with a file as its unit" already pins that result, and because `go` and the empty language give the same result, the row does not show the language reaching the check. The python row beside it already does.

## Rejected

- `candidatesGoSource` in `ResolveGlyphs` has no go:build test through `ResolveGlyphs` (lens:code-tests, MEDIUM): the behaviour did not break before, quarry's Go engine fills `Glyph.Lang` with `go` (the correctness lens read it), and a wrong alphabet fails closed to an ambiguous verdict rather than landing wrong code, so this guards nothing critical under the rubric.
- The `CardTargetDirs` subtest for csharp and none plans is narrow (lens:code-tests, LOW): it is a subtest inside the broad `TestCardTargetDirs`, not a new test, and the only change proposed is reshaping the table.
- `internal/gateslot/template.yaml` describes `{test_targets}` as narrowed (lens:code-affected-set, LOW): the text already limits the narrowing to "for go test", which still holds.
- `GoToolchainAlphabet` reads the shipped language table through a hand-built `Plan` (handler): every hand-built plan in `planparser`, `CheckExportName` before this diff included, resolves its row the same way, and other decision sites such as `loomshed/gates.go` and `landingshed` already read `langtable.Shipped()`, so this adds no new pattern.
- The `two-way` door and the `gate` blast radius (handler): the diff changes no record or board format and no config key's meaning. On python and dotnet hubs `{test_targets}` already fell back to every target when `go list` failed, and the loom checks it changes are gates too.
