---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/shellguard/foreignscript.go#unrowedScriptInterpreters
    summary: perl, ruby and php are hard-coded as a language list in shellguard, outside langtable, which PATTERN-code-conventions (No hard-coded choice) forbids; a later ruby row could not lift ruby for its own hub without a shellguard edit
    fix: "Move the list into the language table's one file: add a top-level key beside `languages` in internal/langtable/languages.yaml (for example `unrowed_script_interpreters: [perl, ruby, php]`), add it to `tableFile` in internal/langtable/langtable.go, check each entry against `interpreterPattern` in Parse, keep it on `Table` and expose it through a method such as `UnrowedScriptInterpreters() []string`. In internal/shellguard/foreignscript.go delete `unrowedScriptInterpreters` and have `foreignScriptInterpreters` append `languages.UnrowedScriptInterpreters()` minus any name the hub's own row lists in `Files.ScriptInterpreters`, so a row that later claims one lifts it for its own hub. Update docs/languages.md, whose new bullet says perl, ruby and php are refused in every hub, to name the new key."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/shellguard/rows.go:656
    summary: "Rows reads the package-level langtable.Shipped() instead of being handed the shipped table, against PATTERN-language-table: a site that reads every row in every hub, such as the shell guard, is handed the shipped table at its call"
    fix: "Give `shellguard.Rows` a `languages langtable.Table` parameter beside `language` and pass it to `foreignScriptRow` in place of `langtable.Shipped()` at rows.go:656. Each production caller passes `langtable.Shipped()`: claudeengine settings.go `shellGuardDenies` and manifest.go `guardCandidates` (thread it through `standingDeniesFor` the way `language` is threaded), and codexengine guards.go `installedGuards` and manifest.go `guardCandidates` (carry it in `guardInputs` and `launchFacts` beside `language`). Tests and init calls pass `langtable.Shipped()` or a table they parsed. The init check at rows.go:955 may keep reading `langtable.Shipped()`, since it checks the shipped rows at load."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: internal/shellguard/rows.go:90
    summary: "the python row's text still tells every session that setting shuttle.deny_python: false lets Python through, but in a hub of any other language the foreign-script row refuses python3 to a run session whatever that switch says; with the template default deny_python: true a Go-hub run session gets both notices and both steers"
    fix: "Reword `pythonRefusal` at internal/shellguard/rows.go:90 so its way forward holds beside the foreign-script row: the switch lifts the python row alone, and in a hub whose language is not Python a run session stays refused Python by the foreign-script row and names the need in its report. Reword the `deny_python` comment in internal/shuttleengine/template.yaml:14 and the python guardrail clause in docs/overview.md:967 the same way, naming that the switch does not lift the refusal a run session of a non-Python hub gets. The checkTexts rules (no quote or backslash) still apply to the new steer text."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/launchguards.go:45
    summary: "a gate.scoper of the wrong YAML type, such as scoper: [go], makes the fallback's yaml.Unmarshal fail into the string field, so LoadLaunchGuards returns loadErr and refuses every session launch, the orch's included; LoadRefuseRaw decoded refuse_raw alone and launched with a warning"
    fix: "In the fallback struct of `LoadLaunchGuards`, declare `Scoper` as `yaml.Node` (or `any`) instead of `string`, and pass its value to `langtable.Shipped().Lookup` only when it is a scalar string; any other shape gives the zero row, as a scoper naming no row does. Add a row to the codex `TestPrepare_InstallsGuardsFromItsInputs` table (internal/shuttleengine/codexengine/prepare_test.go) seeding `scoper: [go]` beside a valid refuse_raw, wanting the refuse list, the zero language and no error."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "the change description calls the door two-way though the diff changes what shuttle.deny_python means (false no longer lets Python through to a run session of a non-Python hub), and its Design decisions claim that the python row's switch-off advice now reaches only interactive sessions and Python hubs, which the code does not bear out: the python row is installed in every run and announced whenever deny_python is true"
    fix: "In _lym/landing/summary.md set the `## Merge danger` line to `**Door:** one-way`, keeping the one-word blast radius. In `## Design decisions` replace the sentence about the python row's advice with what the code does: the python row and its notice still reach every session while shuttle.deny_python is true, and in a non-Python hub a run session's python3 is refused by the foreign-script row whatever that switch says. Name the meaning change of shuttle.deny_python there."
  - id: F6
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/shellguard/foreignscript.go#foreignScriptInterpreters
    summary: "a hub on the none scoper, whose language lym does not know, is refused every interpreter, and every hub is refused perl, ruby and php, though the board entry refuses only a language the repository does not use as read from what lym knows; the steer then claims none of them runs the language this repository is written in, which lym cannot know for such a hub"
    fix: "Choose one: (a) accept it: a none-scoper hub and an unrowed language are refused every listed interpreter, and reword the steer's opening in `foreignScriptWayForward` so it claims only that none of them is the hub's language row; or (b) add no foreign-script row when the hub's row lists no source extension (the none row), so a hub whose language lym does not know keeps its interpreters, and add a `TestRows_PatternsDenyAndAllow` row for it."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/langtable/langtable.go:778
    summary: Parse refuses a source extension two rows share but not a script interpreter two rows share, so a shared interpreter would be refused to a hub of either row, contradicting docs/languages.md (every row's interpreters but its own hub's row's); latent, since no shipped rows share one
    fix: "In `Parse` in internal/langtable/langtable.go, refuse a script interpreter two rows name, the way it refuses a shared source extension (`rows %q and %q both name the script interpreter %s`), and add a row for it to `TestParse_RefusesAMalformedTable`."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1006
    summary: the Codex engine paragraph lists the shell guard rows it installs with their install conditions but omits the foreign-script row and its non-interactive condition
    fix: "In docs/overview.md:1006, after the clause naming the `lym-dir-outside-anchor` row, add that the `foreign-script` row is installed and announced in every launch that is not interactive when the hub's gate config names a language row."
  - id: F9
    severity: LOW
    class: scope
    origin: handler
    location: internal/shuttleengine/codexengine/guards_test.go#TestInstalledGuards_CoverEveryRow
    summary: no test pins that an interactive session keeps every interpreter; every row test of installedGuards and buildSettings renders the rows over the zero language, so flipping the SwitchDenyForeignScripts entries to always true breaks nothing
    fix: "In `TestInstalledGuards_CoverEveryRow` (internal/shuttleengine/codexengine/guards_test.go), build the rows over the shipped go row and add two rows: an autonomous launch whose installed set holds `foreign-script`, and an interactive launch (`guardInputs{interactive: true, language: goRow}`) whose installed set lacks it. Unverified: that the test's existing expected sets need no other change once the rows carry a language."
---

### [BLOCKING] perl, ruby and php are a hard-coded language list in shellguard

**Location:** `internal/shellguard/foreignscript.go:14`
**Issue:** `unrowedScriptInterpreters = []string{"perl", "ruby", "php"}` names the script interpreters of three languages in shellguard.
PATTERN-code-conventions, No hard-coded choice, says no code path branches on a language literal outside `internal/langtable`, that a new language is a new row, and that a change never adds another such literal.
A ruby row added later could not lift `ruby` for its own hub without an edit to shellguard, since `foreignScriptInterpreters` appends the fixed list unconditionally.
No `Pattern-Departure:` trailer in the range excuses it.

### [BLOCKING] Rows reads the package-level shipped table

**Location:** `internal/shellguard/rows.go:656`
**Issue:** `Rows` calls `foreignScriptRow(langtable.Shipped(), language)`.
PATTERN-language-table, The table, says a site that reads every row in every hub, naming the shell guard, is handed the shipped table at its call, and that no decision site reads a package-level table.
`foreignScriptRow` takes the table as a parameter, but its one production caller fetches it itself, so no caller or test can hand it a parsed table.

### [MEDIUM] The python row's way forward contradicts the foreign-script row

**Location:** `internal/shellguard/rows.go:90`
**Issue:** `pythonRefusal` tells the session to ask for `shuttle.deny_python: false`.
The template default is `deny_python: true` (`internal/shuttleengine/template.yaml:14`), and the python row is installed in every run and announced while that value is true.
In a Go hub, a run session therefore gets both rows' notices, and a `python3` call meets both steers.
Following the python steer's advice changes nothing for that session, because the foreign-script row still refuses `python3`.
The same promise stands in the template comment and in `docs/overview.md:967`.

### [MEDIUM] LoadLaunchGuards refuses a launch over a mistyped scoper

**Location:** `internal/gateslot/launchguards.go:45`
**Issue:** The fallback struct decodes `scoper` into a `string`.
A `scoper: [go]` value makes `LoadConfig` fail, and the fallback's `yaml.Unmarshal` fails on it too, so the function returns `loadErr` and every launch is refused.
`LoadRefuseRaw` decoded `refuse_raw` alone and launched with a warning, as the function's own doc comment still promises: a key the launch does not read never refuses it.

### [MEDIUM] The change description's door and python claim

**Location:** `_lym/landing/summary.md`
**Issue:** The diff changes what `shuttle.deny_python: false` means for a run session of a non-Python hub.
The rubric makes a `two-way` call a finding when a diff changes what a config setting means.
The Design decisions also claim that the python row's switch-off advice now reaches only interactive sessions and Python hubs.
That claim fails under the template default: `shellSwitchAnnounced` and `switchAnnounced` announce the python row whenever `DenyPython` is true, in every hub.

### [MEDIUM] A none-scoper hub and unrowed languages are refused regardless of the repository

**Location:** `internal/shellguard/foreignscript.go:25`
**Issue:** The board entry refuses an interpreter of a language the repository does not use, read from what lym knows.
For a hub on the `none` row, lym knows no language, yet every listed interpreter is refused.
perl, ruby and php are refused in every hub, including one whose repository is written in one of them.
In those hubs the steer's opening clause claims more than lym knows.
Whether to accept this or exempt such hubs is the author's call.

### [LOW] Parse admits an interpreter two rows share

**Location:** `internal/langtable/langtable.go:778`
**Issue:** `Parse` refuses a shared source extension but not a shared script interpreter.
A shared interpreter would be refused to the hubs of both rows, against the rule `docs/languages.md` states.
No shipped rows share one today, so the defect is latent.

### [LOW] The Codex overview omits the foreign-script row

**Location:** `docs/overview.md:1006`
**Issue:** The paragraph lists the conditional shell guard rows Codex installs and what decides each, and leaves the new row out.

### [LOW] No test pins the interactive exemption

**Location:** `internal/shuttleengine/codexengine/guards_test.go`
**Issue:** The engine tests that check installed rows render them over `langtable.Row{}`.
The two Prepare rows that seed a gate config cover only an autonomous spec (Claude) or compare inputs alone (Codex).
So the `!in.interactive` entries, which keep an orch or operator session's interpreters, could change and no test would catch it.

## Rejected

- Affected-set F3, Claude half: `docs/overview.md:966-972` lists five Bash guardrails and already leaves out the tmux, publish, read-only and peer-grant rows, so it is no complete enumeration and the new row's absence makes nothing in it wrong. The Codex half is kept as F8.
- Focus, the `nilLegal` entry: `shuttleengine.Config.Language` is never filled through deps, since each engine fills it on its own copy in `Prepare`. Its zero row's nil pointers are no missed wiring, so the skip hides nothing.
- Focus, hubs with more than one language: neither langtable nor gateslot holds a per-project language row. `gate.scoper` is the only place lym records a hub's language, so reading the scoper's row alone covers what the entry calls "scoper or project rows".
- Focus, a scoper naming no row and an absent gate config: both yield the zero row and no foreign-script row, as `LaunchGuards` documents. A full load refuses an unknown scoper, so only the fallback reaches that case, and the gate refuses every call there until the config is fixed.
- Focus, the fallback test: the `ScopelessGateKey…` rows of both engines' Prepare tests drive the fallback, and the Codex row asserts the go row it returns.
- Focus, changed tests outside the default tier: the rubric's list of changed tests left unrun is `none`.
