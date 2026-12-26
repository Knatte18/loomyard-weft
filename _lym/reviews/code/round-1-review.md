---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/configcli/presetadd.go:148
    summary: "A preset takes over the language's lowest existing tier even when that is the billed tier3 or a manual tier, replaces it whole, and adds it to no gate key, so no gate runs the added language's tests."
    fix: "In tierNumbersFor, reuse an existing tier of the language only when its number is not gateslot.BilledTier and its Manual field is false; any other tier of the language stays untouched and a new number is taken. Also return, as added, a reused tier that no entry of gate.Gates lists, so gateKeysWith puts it under the gate keys. Update the function's docstring and the lines on reused tiers in internal/configcli/doc.go to say so. A preset written twice must still add no second tier, which checkPresetsBeside asserts."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/configcli/presetadd.go:97
    summary: "In a hub of several languages, running the preset of the row gate.scoper names joins *.md and docs/* into gate.inert_paths and resets gates.weave.scope to diff for every language, while the envelope says the other languages' settings are as they were."
    fix: "In gateSettingsBeside, replace the blanket ownsHub case of the second loop: when ownsHub is true keep gateslot.ScoperKey and gateslot.BuildKey, and in every hub with other languages keep a list setting other than inertPathsKey, so inert_paths and gates.weave.scope are never written there. Remove the 'Unless gate.scoper names the preset's language' exception for inert paths and gate scopes from internal/configcli/doc.go, leaving it for gate.scoper and gate.build. In checkPresetsBeside (internal/configcli/preset_test.go), let the re-run loop also compare again.gate.InertPaths and again.gate.Gates with those of got, for the hub's own row too."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/configcli/presetadd.go:168
    summary: "gateKeysWith adds the new tier only to keys that list the lowest tier by number, so a key such as finalize {tiers: [1]} whose tier1 covers tier0 is skipped, and landing never runs the added language's tests with no word of it."
    fix: "In gateKeysWith, count a gate key as running the lowest tier when it lists that number or lists a tier whose Covers holds it, directly or through another covered tier (gateslot.Tier.Covers is exported, read through gate.Tier). Keep the exclusions of scope marked and hardenshed.LiveGateKey. Say 'runs the hub's lowest tier, itself or through a tier that covers it' in the function's docstring, internal/configcli/doc.go, the verb's Long text in internal/configcli/preset.go and step 2 of the setup in docs/languages.md."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/redfirstlanguage.go:156
    summary: "Files that cannot hold a changed test make an unjudged language count, which turns a held green or no-test result into a pass: a deleted .rs or Python test file, an inert file of an unjudged language, and for a none row another language's build file such as go.mod."
    fix: "In runLanguagesRedFirst, hand mayHoldChangedTest only those of diff.changed the working tree under diff.root still holds (os.Stat on the slash path converted with filepath.FromSlash), leaving diff.changed itself whole for the kinds' runs. In mayHoldChangedTest, let a file l.cfg.Inert matches count for no language whose unjudged is set. In the branch for a row with no source extension, also treat as owned a file whose base name or extension is in Files.BuildConfig.BaseNames or Files.BuildConfig.Extensions of another of the hub's rows. Bring the docstring, the matching lines of internal/gatecli/redfirstdoc.go and the red-first bullet of docs/languages.md in line."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/redfirstlanguage.go:211
    summary: "Tests the check cannot judge outrank green tests and a missing test, so a Go fix that the gate held before now passes when the diff also changes any .rs file, or in a hub with a none tier almost any other file; the board entry does not settle this precedence."
    fix: "Leave the precedence in place and defer the finding to the run's parent, who chooses: accept that exit 5 of one language excuses green or missing tests of another, since the unjudged tests might be the red ones, or have green and no-test ends of a judged language decide before unjudged ones in joinRedFirstReports, at the price of holding a fix whose real test is one the check cannot judge."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/configcli/preset.go:140
    summary: "The envelope, the verb's help and the setup guide say the other languages' settings stay as they are, but the python preset also writes shuttle.deny_python false, which lifts the python guard for every session of the hub; only configcli's doc.go says so."
    fix: "Keep the write, since a Python hub needs it. In applyPreset's beside branch, word the message so that it claims only the other languages' tiers and builds are unchanged, and in presetForHub collect each kept setting outside the gate module that is no list, as its full key name through configengine.KeyName, and name those keys in the message as set for the whole hub. Say in the Long text and in step 2 of docs/languages.md's setup that a preset's single-value keys of other modules, such as shuttle.deny_python, act on the whole hub."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/configcli/presetadd.go:80
    summary: "languagesBeside misses a language present only through a tier that names no scoper but counts its tests, so in a rust hub with such a pytest tier the rust preset is written plain and replaces the lens set, skills and refused raw runs, the Python entries included."
    fix: "In languagesBeside, after the loop over gate.HubLanguageRows(), append gate.TestedLanguage(tier) for each tier of gate.TierNumbers() when that name is neither language nor already listed. tierNumbersFor reads the same function, so the two then agree."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/redfirstcheckout.go:283
    summary: "When a further language's tier has no build of its own, red-first runs the hub's gate.build, and the refusal that it made no packages tells the reader to change that build, which is the other language's."
    fix: "In ensurePackages, when len(c.cfg.HubLanguages()) > 1 and one of the builds that ran has an empty Tier, pass tierKeyName(tierName(tiers[0]), buildKey) to language.buildWayForward in the 'passed in the worktree but made no' refusal in place of ran, as the refusal for an undeclared build above it does. Keep ran as the name of what passed."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/redfirst.go:240
    summary: "The no-module refusal says to declare tier0 or tier1 at the Go module's root, which in a hub whose Go tier is another number points the reader at the other language's tier."
    fix: "Word the way forward as setting the dir of the hub's lowest Go tier to the Go module's root with lym config gate from the prime, since goModuleOf reads that tier. Change the expected text in the row ATierDirHoldingNoGoModuleIsRefused at internal/gatecli/redfirst_integration_test.go:119 to match. The row's other expected text still pins the refusal; that the row fails when the refusal is broken is unverified."
  - id: F10
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/configcli/preset_test.go:278
    summary: "The tests over every row assume facts of today's rows: one tier per preset at a fixed number, a lens_set equal to the row's name, and one row with no source extension, so a new row can need a test edit, against the operator's decision. No test reads shuttle.deny_python either."
    fix: "In checkPresetsBeside, find an added language's tiers by got.gate.LanguageOf(tier).Name instead of by gateslot.BilledTier + 1 + i, compare each with the tiers of a fresh hub of that preset, assert none has the number gateslot.BilledTier, and build the wanted lens set by appending alone.lenses instead of using wantLanguages. In checkRedFirstBeside (internal/gatecli/scopekind_test.go), want every row with no source extension, in the order redFirstLanguages gives them, when the changed file is the unowned one. Both are loops over langtable.Shipped() already; that each still fails once the code it covers breaks is unverified."
  - id: F11
    severity: LOW
    class: consistency
    origin: handler
    location: docs/languages.md:43
    summary: "The input_paths example declares a Python tier as tier3, while the new setup section says to take no tier3 for a further language, since it is kept for a billed tier."
    fix: "Change tier3 to tier4 in the YAML example at docs/languages.md lines 41 to 46."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/language.go:59
    summary: "ViewOf's docstring still says the view serves scoping alone, though red-first now runs a language's tests and builds through it."
    fix: "Replace the sentence with one that states only the fact: a tier of the view with no build step of its own still reads the hub's."
  - id: F13
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomshed/redfirstgate.go:302
    summary: "On exit 1 the gate's findings say the check judged none of the diff's tests, but with several languages one may be refused after another's tests were judged green."
    fix: "In redFirstFailure's default branch say the check did not judge every test of the diff, and reword the sentence at line 55 of NewRedFirstGate's docstring the same way. Whether a loomshed test asserts the old words is unverified; if one does, change its expected text in the same edit."
  - id: F14
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:292
    summary: "This line and the verb's Short text in internal/configcli/preset.go line 26 still describe lym config preset only as setting up a new hub."
    fix: "Add that it also adds the language to a hub that has others, in both places."
---

The diff makes the three changes the board entry asks for.
Red-first runs per language and joins one verdict, a preset adds a tier with its own `scoper` and `build`, and `docs/languages.md` covers both layouts.
The code that chooses between languages names none of them.
No finding blocks.
The MEDIUM ones are hubs set by hand that the preset handles wrongly, and cases where the red-first gate passes a fix it used to hold.

I ran `lym gate test` over `internal/configcli`, `internal/gatecli` and `internal/gateslot` at tier0: 1899 discovered, 1857 passed, 42 skipped, 0 failed.
A filtered tier1 run over `internal/gatecli`, naming the Go, Python and TypeScript red-first tests, passed all 44.
Every faulty case below was traced through the code, not reproduced by a run.

### [MEDIUM] A preset takes over a billed or manual tier

**Location:** internal/configcli/presetadd.go:148

**Issue:** `tierNumbersFor` picks the first tier whose tested language is the preset's and keeps `gateslot.BilledTier` off new numbers only.
In a Go hub with a hand-made `tier3` of Python tests, `lym config preset python` replaces that tier whole, so `billed: false` or `manual` is lost.
`added` stays empty, so `gateKeysWith` lists the tier nowhere and no gate runs the Python tests.

### [MEDIUM] The hub's own preset changes settings every language shares

**Location:** internal/configcli/presetadd.go:97

**Issue:** With `ownsHub` true every setting is kept.
In a Python hub with a Go tier whose tests read `docs/`, running the Python preset again puts `docs/*` back in `gate.inert_paths`, and a docs change then runs no Go tier.
The entry asks that the other language's settings stay, whichever row `gate.scoper` names, and the envelope claims they did.

### [MEDIUM] A gate key that runs the lowest tier through a covering tier is skipped

**Location:** internal/configcli/presetadd.go:168

**Issue:** The check is `slices.Contains(key.Tiers, lowest)`.
A key `finalize: {tiers: [1]}` with `tier1` covering `tier0` runs the lowest tier's tests, yet gets no new tier.
Landing then never runs the added language, and the call does not say so.

### [MEDIUM] Files that can hold no changed test leave a language unjudged

**Location:** internal/gatecli/redfirstlanguage.go:156

**Issue:** `mayHoldChangedTest` reads only the path.
In a Go hub with a Rust tier, deleting `old.rs` beside a fix whose Go tests are green on the base turns exit 3 into exit 5, which the gate passes.
In a Go hub with a `none` tier, a changed `go.mod` does the same.

### [MEDIUM] Unjudged tests excuse green or missing tests of another language

**Location:** internal/gatecli/redfirstlanguage.go:211

**Issue:** `joinRedFirstReports` ranks exit 5 over exits 3 and 4, and `decideRedFirstRun` passes exit 5.
A Go fix with no test, or with only green ones, passes once the diff also changes a Rust file.
Before the diff the gate held it.
The writer states this as a design decision, and there is a case for it, but it loosens a gate and the board entry does not settle it.

### [MEDIUM] The preset lifts the python guard while saying nothing else changed

**Location:** internal/configcli/preset.go:140

**Issue:** The Python row's preset holds `shuttle.deny_python: false`, which `presetForHub` passes on as it stands.
The key switches the guard for every session of the hub.
The message, the help and the guide's list of what a further preset changes all leave it out.

### [LOW] A language known only by a tier's counter is not seen beside

**Location:** internal/configcli/presetadd.go:80

**Issue:** `languagesBeside` reads `HubLanguageRows` and `LanguageOf`, while `tierNumbersFor` reads `TestedLanguage`.
A Rust hub with an unnamed `pytest` tier gets the plain Rust preset, whose lists replace the hub's.

### [LOW] The no-packages refusal points at the other language's build

**Location:** internal/gatecli/redfirstcheckout.go:283

**Issue:** `BuildsOf` falls back to `gate.build` for a tier with no build.
In a Go hub that build passes and makes no `.venv`, and the refusal says to make `gate.build` create it.
The diff corrected only the refusal for an undeclared build.

### [LOW] The Go module refusal names tier0 or tier1

**Location:** internal/gatecli/redfirst.go:240

**Issue:** `goModuleOf` reads the hub's lowest Go tier.
In a Python hub whose Go tier is `tier4`, following the text would repoint the Python tier.

### [LOW] The tests over every row hold facts of today's rows

**Location:** internal/configcli/preset_test.go:278

**Issue:** The operator asked that a new row be covered with no edit.
A row whose preset holds two tiers or another lens set fails `checkPresetsBeside`, and a second row with no source extension fails `checkRedFirstBeside`.

### [LOW] The guide's example uses the tier number it says to avoid

**Location:** docs/languages.md:43

**Issue:** The example declares `tier3` with `scoper: python`.
The new section says "Take no `tier3` for it, which is kept for a billed tier."

### [LOW] ViewOf's docstring is out of date

**Location:** internal/gateslot/language.go:59

**Issue:** It says "The view serves scoping alone", while red-first now runs through the view and `PATTERN-language-table` names that use.

### [NIT] The gate says no test was judged when some were

**Location:** internal/loomshed/redfirstgate.go:302

**Issue:** Exit 1 now also comes from a call that judged one language's tests green and was refused in another.
The run stops either way, so only the wording is wrong.

### [NIT] Two short descriptions leave out the new use

**Location:** docs/overview.md:292

**Issue:** This line and the verb's `Short` say only that the preset sets up a new hub.

## Focus entries

- Every setting of every preset: F2 and F6. The joined lists keep the hub's entries, since the templates of those keys are empty.
- Any combination of languages: F1, F3 and F7. A new hub on the `none` row and a hub with no tiers behave as documented.
- Tests over every row: F10. The preset test does add each preset after the other added ones.
- Which files count: F4. A hub of one language always runs that language, as before.
- Joining verdicts: F5 and F13. An exit above 128 ends the whole call, and the guide's precedence matches the code.
- Running through `ViewOf`: F8, F9 and F12. The shared-build choice reads the tier's own row, and the Go module is that of the lowest Go tier.
- Language names in the choosing code: not a defect, none found.
- Docs and contracts: F6, F11 and F14. The darn recipe, the fragment and the pattern file match the code.

## Rejected

- A signal during a red-first build of one language lets the next language run: `worktreeBuild.run` installs no signal handler of its own, so the signal ends the process.
- The tier1 row that now passes a real base SHA in place of `HEAD` is a loosened check: it still asserts the same exit and both texts, and passes.
- The preset now refuses to run when the gate config does not load: it must read the hub's languages first, and the refusal names its way forward.
