---
verdict: APPROVED
findings:
  - id: F1
    carries: F6
    severity: MEDIUM
    class: design
    location: internal/shellguard/rows.go#Rows
    summary: "The arbiter's ruling on F6 is not built: Rows adds the foreign-script row for any named language row, so a hub on the none scoper, whose row lists no source extension, is still refused python, python3, node, nodejs, perl, ruby and php, and its steer still claims none of them runs the repository's language. The texts that describe the row (the pythonRefusal steer in rows.go, the shellguard doc, docs/languages.md, docs/overview.md, the deny_python comment in internal/shuttleengine/template.yaml, internal/languageconfig/doc.go and the configcli help line) say a hub whose gate.scoper names any row other than python is refused Python, which the ruling makes false for the none row; no TestRows_PatternsDenyAndAllow row pins the none hub."
    fix: "Build what the ruling leaves to build. The ruling reads: \"Option (b): add no foreign-script row when the hub's language row lists no source extension (the none row). Such a hub keeps every interpreter, perl, ruby and php included. Add a TestRows_PatternsDenyAndAllow row that pins this. Hubs whose row lists source extensions keep the refusal and its steer unchanged.\" (1) In internal/shellguard/rows.go#Rows, change the guard `if language.Name != \"\"` to `if len(language.Files.SourceExtensions) > 0` (the zero row has none, so it still adds no row), and reword the Rows doc comment's sentence on the language row to say a row that lists a source extension adds the foreign-script row, and the zero row and a row with no source extension add none. (2) In internal/shellguard/rows_integration_test.go#TestRows_PatternsDenyAndAllow, extend the existing loop that asserts no foreign-script row for the zero row so it also renders Rows over `langtable.Shipped().Lookup(\"none\")` and fails on a foreign-script row there. (3) Replace the phrase naming a hub whose gate.scoper names a row other than python with one naming a hub whose gate.scoper names a row, other than python, that lists source extensions (or equivalent wording) in pythonRefusal (rows.go), in internal/shellguard/doc.go's foreign-script paragraph, in docs/languages.md's script_interpreters bullet, in both guard paragraphs of docs/overview.md, in the deny_python comment of internal/shuttleengine/template.yaml, in internal/languageconfig/doc.go and in the configcli help line in internal/configcli/configcli.go (which also lacks a space in `scopers,and`); the golden file internal/shuttleengine/claudeengine/testdata/settings-golden.json then regenerates with the pythonRefusal text. (4) In _lym/landing/summary.md, say under Shell guard that a row with no source extension, the none row, adds no row, and add the none-hub test row under Tests. Unverified: that the engine tests which seed a gate config (TestPrepare_WritesArtifactsAndReturnsConsistentLaunch in claudeengine, TestPrepare_InstallsGuardsFromItsInputs in codexengine) resolve gate.scoper to go rather than to the none of internal/gateslot/template.yaml:64; they expect the go row today, so they should be unaffected, but I did not trace which layer sets go."
prior:
  - id: F1
    status: resolved
    answer: perl, ruby and php now live in languages.yaml under unrowed_script_interpreters, Parse checks them against interpreterPattern, and foreignScriptInterpreters subtracts the hub row's own interpreters, so a row that claims one lifts it for its hubs; the claiming-hub rows in TestRows_PatternsDenyAndAllow pin it.
  - id: F2
    status: resolved
    answer: shellguard.Rows takes a languages langtable.Table parameter; the claude engine threads it through standingDeniesFor, shellGuardDenies and guardCandidates, and the codex engine carries it in guardInputs and launchFacts, as the fix asked.
  - id: F3
    status: resolved
    answer: pythonRefusal, the deny_python template comment and the docs/overview.md python clause now say the switch lifts the python guard alone and that a run session of a hub whose gate.scoper names a row other than python stays refused; the fixer's narrower wording is accurate for the code as it stands. The none-row wording change the F6 ruling forces is carried in F1.
  - id: F4
    status: withdrawn
    answer: Accepted. configengine.Load's MissingKeys check (internal/configengine/config.go:284-289) refuses the merged stack before the fallback's struct decode, and the earlier LoadRefuseRaw made the same call, so the launch refusal is unchanged by this diff.
  - id: F5
    status: resolved
    answer: The Merge danger door is one-way, and Design decisions name the meaning change of shuttle.deny_python and state that the python row and notice still reach every session while the switch is true.
  - id: F6
    status: open
    answer: Carried as F1. The ruling chose option (b), and the code still adds the foreign-script row for the none row, since Rows tests only language.Name.
  - id: F7
    status: resolved
    answer: foreignScriptInterpreters subtracts the hub row's own interpreters, so an interpreter two rows share is refused to neither row's hubs; this removes the premise without a Parse refusal.
  - id: F8
    status: resolved
    answer: The Codex paragraph of docs/overview.md now names the foreign-script row and its non-interactive install condition.
  - id: F9
    status: resolved
    answer: TestInstalledGuards_CoverEveryRow gains AutonomousInAGoHub and InteractiveInAGoHub rows, and TestBuildDenyNotice_SentenceContent checks the claude engine installs and announces the row only when not interactive.
---

### [MEDIUM] The none-scoper ruling on F6 is not built

**Location:** internal/shellguard/rows.go#Rows

**Issue:** The arbiter ruled option (b) on F6: a hub whose language row lists no source extension, the none row, gets no foreign-script row and keeps every interpreter.
`Rows` still adds the row whenever `language.Name != ""`.
The none row (internal/langtable/languages.yaml) has `script_interpreters: []`, so `foreignScriptInterpreters` returns every interpreter of the table and the unrowed list.
A none-scoper hub is refused all seven interpreters, and its steer says none of them runs the language the repository is written in, which lym cannot know there.
`internal/gateslot/template.yaml:64` ships `scoper: none`, so this is the default for a hub that never set its scoper.
The commit 0a7ec6122 adds no row only when the table leaves no interpreter to refuse, which is a different case.
Several texts state the rule as any row other than python, and the ruling makes that false for none.
No `TestRows_PatternsDenyAndAllow` row pins the none hub.

## Focus answers

- Unrowed interpreters come from `unrowed_script_interpreters` in languages.yaml, read through `Table.UnrowedScriptInterpreters`.
  A later row lists one to lift it for its own hubs with no shellguard edit.
  Parse accepts an interpreter two rows name, and both rows' hubs may then call it.
  That is consistent with the docs and is no defect.
- `shellguard.Rows` is handed the table at each call.
  Codex fills `guardInputs.languages` and `launchFacts.languages` from `langtable.Shipped()` in Prepare.
  Claude passes `langtable.Shipped()` into `standingDeniesFor` and `guardCandidates` at its call sites in buildSettings, buildDenyNotice and manifestInputsFor.
  That is what F2 asked for, and I raise no new finding on it.
- Python texts: with deny_python true, a Go-hub run session is refused python3 by both rows.
  Both texts say the switch cannot lift the foreign-script refusal.
  With deny_python false, the python row stays installed but its live check allows the call, and its notice is dropped.
  The foreign-script row still refuses the call and announces itself.
  A Python-hub run session gets only the python row, which the switch lifts.
  These texts match the code, apart from the none row (F1).
- None scoper: every listed interpreter is refused, and the steer claims more than lym knows (F1).
- LoadLaunchGuards with a non-string scoper: the full load and the fallback's `configengine.Load` both refuse with missing keys, so the launch is refused, as before this diff.
  The doc comment's line on a stack that does not merge covers it.
  I accept F4's rebuttal.
- Engine tests: codex `TestInstalledGuards_CoverEveryRow` and claude `TestBuildDenyNotice_SentenceContent` each fail if an interactive session gets the row or an autonomous one loses it.
- Summary and overview: the door is one-way and the blast radius is one word.
  The Design decisions match the code.
  Both overview paragraphs name the row: the Codex one with its install condition, the Claude one through the python clause.
  None of them yet reflects the none-row ruling (F1).
