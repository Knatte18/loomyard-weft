---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: "lens:code-correctness"
    location: internal/gatecli/scopekind.go#cardSeeds
    summary: "Under --card, a tier of a row with no source extension, such as none, runs nothing when the cards name only symbols of another hub language."
    fix: "In cardSeeds, drop a seed with a Language only when the call config's own row lists source extensions, so return seeds unfiltered when len(row.Files.SourceExtensions) == 0. deriveWholeScope then sees a seed with an empty File and runs the tier whole, as rule 4 of docs/languages.md says for such a row. Say so in the comment of cardSeeds. Add the case to the tests over every row in internal/gatecli/scopekind_test.go: with InertPaths set, call scopeKindOf(view).derive with form scopeCard, a Go plan and one card targeting internal/x#Run, for the view of each row that lists no source extension beside a go tier, and want its tiers whole. Unverified: that the test can build scopeCall with a plan in code and no location; deriveWholeScope reads neither location nor green in the card form."
  - id: F2
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: internal/gatecli/tierlanguage.go#withCardInputTiers
    summary: "input_paths is not applied to a card target that names a symbol, so a tier whose declared input is the symbol's file runs nothing."
    fix: "In withCardInputTiers, also match the files a target may lie in when planparser.RefFile gives none: take the directory planparser.RefScope returns with isFile false, list the regular files directly in it under call.root, and add their worktree-relative slash paths to files. When that directory cannot be read, run whole each kept tier that sets InputPaths and whose row is not the plan's own (plan.Row), with a stderr line that says the target's file is unknown. State in the function's comment that a target naming a symbol counts for every file of its package directory. Add the case to the mixed Go and dotnet step of internal/gatecli/scopes_integration_test.go: a go card on a symbol of a package whose files a dotnet tier's input_paths matches runs that tier whole. Unverified: that writeCardPlan can write a card with a symbol target."
  - id: F3
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: internal/planparser/seed.go#seedOfOtherLanguage
    summary: "An extensionless file such as Makefile is seeded as a symbol of the plan's language, so every other language's tiers skip it instead of running whole."
    fix: "In seedOfOtherLanguage, set seed.Language only when ParseRef succeeds and the parsed glyph is not a self glyph (parsed.IsSelf() is false, the method ParseRef itself uses). A self glyph then yields a seed with none of File, Names and Language, which the scope kinds already run whole for. A card that targets a whole package, such as docs#, then runs the other languages' tiers whole too, which is the safe side since the function reads no disk. Update the function's comment and the CardSeeds comment, and add Makefile# to the refs of the row AGoPlanSeedsADotnetScoperTheFilesItNamesAndItsLanguageForASymbol in internal/planparser/seed_test.go, wanting a seed with only its Ref."
  - id: F4
    severity: MEDIUM
    class: design
    origin: "lens:code-scope"
    location: internal/gateslot/tierchecks.go#checkTiersTogether
    summary: "covers accepts a pair where one tier names no scoper and counts another language's tests, so the covered tier is dropped without running and without a line."
    fix: "In checkTiersTogether, compare the language whose tests each tier runs, not scoperOf alone. That language is the counter's owner row when cfg.CountsAnotherLanguage(tier) holds, read through cfg.Languages.CounterOwner, else scoperOf. Refuse the pair with the existing covers message when the two differ, naming those languages. testedLanguage in internal/gatecli/tierlanguage.go computes the same thing, so move it to a Config method in internal/gateslot and have both callers use it. Two pytest tiers with no scoper in a go hub must still load, since both run one language. Add one refused row to the load table of internal/gateslot/config_test.go beside the row \"covers a tier that is not lower\": scoper go, a go-json tier0 and a pytest tier1 with results junit and covers [0]."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: "lens:code-scope"
    location: internal/gatecli/scope.go#narrowDiffOnlyTiers
    summary: "At a landing key, a diff_only tier and every tier of a low-risk change now skip other hub languages' source, and tiers of other languages narrow there for the first time, while the goal says landing still runs every tier whole."
    fix: "The operator or the run's parent chooses. Either accept that the opt-in keys gate.tiers.<tier>.diff_only and gate.risk.low_paths narrow each language's tiers at landing by the five rules, as docs/languages.md now says with \"bar a tier it narrows\", and record that decision. Or keep landing as it was: narrowOwnDiffOnlyTiers treats a file for which cfg.OtherLanguageFile holds as one that runs its tiers whole, and narrows only the tiers of the language gate.scoper names, with docs/languages.md and the function's comment changed to match."
  - id: F6
    severity: MEDIUM
    class: design
    origin: "lens:code-scope"
    location: internal/gatecli/scopekind_integration_test.go#checkChangePerLanguage
    summary: "The test over every row asserts nothing about a tier whose own language's file changed, so a new row whose derivation drops its own files would pass it."
    fix: "Add a case to the switch for change.owner == row.Name that fails when the share runs nothing silently, that is when runsNothing holds and share.noTests does not. The case must stand after the existing ones, so a declared input stays wanted whole. Unverified: that every shipped derivation gives whole, modules or noTests for the bare source file this repository holds; where one legitimately selects no test without setting noTests, give the repository a test file beside the source, from facts of the row and never by a list of languages."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/langtable/literalscan_enforcement_test.go#literalExemptions
    summary: "Two checks that exist at the review base are loosened with no Loosened-Check trailer: the literal scan exempts internal/rustimpact/, and checkOtherLanguagesBeside no longer checks that other rows' tiers run whole when no base is known."
    fix: "Commit this round's fixes in a new commit, never an amended one, that carries two Loosened-Check trailers. The first names TestLanguageLiterals_StayInTheTableAndItsAdapters and, as its measured cause, the finding the test prints on this branch with the internal/rustimpact/ entry taken out, which should be the Cargo.toml constant manifestFile in internal/rustimpact/derive.go. The second names TestKindRegistries_CoverEveryDeclaredKind, whose helper lost the computeScope assertion over a hub's tiers of every other row, and the reason that call no longer returns the plain whole scope. Leave out the second trailer when that assertion is put back instead. Unverified: whether the removed call can run with a nil location now, since a hub of several languages reads its parent merge base there."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: "lens:code-affected-set"
    location: pattern/PATTERN-language-table.md:13
    summary: "The rule says any choice that is not about one tier reads the hub's own row, while the guard step, the //lym:only markers and the comment lint now read the row Config.ExtrasView finds."
    fix: "Extend the bullet at line 13 with the third case: a step that a row's gate extras add to a call reads the first of the hub's languages whose row takes them, through Config.ExtrasView, and acts only on the tiers Config.TakesGoExtras holds for."
  - id: F9
    severity: LOW
    class: consistency
    origin: "lens:code-correctness"
    location: docs/languages.md:14
    summary: "The five rules are stated for the --card form too, but a Go tier under --card runs only the packages the cards name, so a card on a file outside every package gives it nothing and an inert file inside a package still selects that package."
    fix: "State the exception beside the rules in docs/languages.md, in the computeScope comment (internal/gatecli/scope.go:270) and in internal/gatecli/doc.go (line 213): under --card a tier of the go row runs the packages that hold the cards' targets, and a target in a directory with no Go source gives it none. Leave the behaviour, which planparser.CardPackages states on purpose, so that a doc folder never reaches go test."
  - id: F10
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/gatecore/marked.go#MarkedScoperRefusal
    summary: "The refusals of --guards and of a marked key say they need the go scoper and advise setting gate.scoper to go, though one tier with scoper go now suffices."
    fix: "Reword MarkedScoperRefusal and the two refusals in planTierRuns (internal/gatecli/tiers.go:317 and :319) to say the call needs a tier of the go row, and offer gate.tiers.<tier>.scoper set to go on a tier of Go tests as the way forward. Change the pinned texts in internal/gatecore/marked_test.go (AScoperWithoutGoExtrasIsRefused) and internal/gatecli/tiers_test.go (the --guards rows under the none and dotnet scopers) with them."
  - id: F11
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: docs/overview.md:2193
    summary: "Docs and comments still tie Go's extras and the none plan seeding to the hub's own row, or claim that a hub with no Go tier refuses --guards, which a hub with gate.scoper go and no Go tier does not."
    fix: "Reword each place to say that one of the hub's languages takes Go's extras: docs/overview.md:2193, docs/dotnet-hub.md:35, internal/gatecli/doc.go:326, internal/gatecli/scope.go:77 and :314, internal/gatecli/only.go:28, internal/gatecli/testcounts.go:31, internal/gatecli/tiers.go:141 and :147, internal/hubgeom/hubgeom.go:260 and internal/beamcli/dobbyprime.go:62. In internal/gatecli/cli.go:150 and :292 say that --main-packages acts on the go tiers. In internal/planparser/plankind.go:33 say that a plan of the none kind seeds through the kind of the row that reads the seeds."
  - id: F12
    severity: LOW
    class: consistency
    origin: handler
    location: internal/gateslot/language.go#CountsAnotherLanguage
    summary: "The goal asks to fix a tier that passes with no test run, and no commit of the range carries a Root-Cause trailer."
    fix: "Add a Root-Cause trailer to the new commit of this round: a tier that names no scoper took the row of gate.scoper without a look at its counter, so a pytest tier in a go hub was handed Go directories and passed with no test run."
---

The per-language derivation, the views and the join of the shares do what the goal asks for the diff forms.
The `--card` form has three gaps where a tier is left out without running, and one of them is a regression that blocks.
This review rests on reading: no build, test or gate call was run in it.

### [BLOCKING] A `none` tier runs nothing for a card that names a symbol

**Location:** `internal/gatecli/scopekind.go`, `cardSeeds` (line 142) and `deriveWholeScope`

**Issue:** Take a hub with a `go` and a `none` tier and `gate.inert_paths` set, and a Go plan whose card targets `internal/x#Run`.
`seedOfOtherLanguage` gives the seed `Language: "go"`, and `cardSeeds` deletes it because `go` is one of the hub's languages.
`deriveWholeScope` then finds no seed that counts and gives each `none` tier the empty share.
A target of `internal/x/x.go` runs the same tier whole.
`docs/languages.md` says a row that lists no source extension "skips none, since its tests may be of any language".
At the review base a plan of another language seeded nothing on that row, and the tier was not narrowed.

### [MEDIUM] A declared further input is missed when a card names a symbol

**Location:** `internal/gatecli/tierlanguage.go`, `withCardInputTiers`

**Issue:** The function matches only the files `planparser.RefFile` returns.
With the example of `docs/languages.md`, a python tier with `input_paths: ["schema/*.json", "cmd/export/*.go"]`, a Go card on `cmd/export#Write` names no file.
Nothing matches, the seed is dropped as Go's, and the tier runs nothing.
The goal says a change to a declared input runs the tier whole.

### [MEDIUM] An extensionless file is taken for a symbol

**Location:** `internal/planparser/seed.go`, `seedOfOtherLanguage`

**Issue:** `canonicalizablePath` turns a target `Makefile` into `Makefile#`.
`RefFile` rejects it, since it has no extension, and `ParseRef` accepts it, so the seed gets the plan's language.
`cardSeeds` drops it, and the tiers of every other language run nothing, where rule 5 runs them whole.

### [MEDIUM] `covers` can drop a tier that counts another language's tests

**Location:** `internal/gateslot/tierchecks.go`, `checkTiersTogether`

**Issue:** The check compares `scoperOf`, which is the hub's row for both tiers when neither names a scoper.
In a Go hub, a pytest tier1 with `covers: [0]` over a go-json tier0 loads, and so does the reverse pair.
`dropCovered` drops the covered tier before `deriveTierShares` looks for miscounted tiers, so its tests never run.
The goal says such a tier runs whole, and `internal/gateslot/doc.go` says a tier covers only tiers of its own language.
It takes a misdeclared hub, but that is the case the goal's bullet is about.

### [MEDIUM] Narrowing at landing now skips other languages' source

**Location:** `internal/gatecli/scope.go`, `narrowDiffOnlyTiers`, `narrowOwnDiffOnlyTiers` and `narrowTiersByDir`

**Issue:** The operator chose the skip "before landing", and the goal says "Landing still runs every tier whole".
On a key of scope `all`, a `diff_only` tier, and on `finalize` every tier of a change ranked low, now passes over other languages' source and can run nothing.
At the review base only the hub's own tiers narrowed there.
Both keys are opt-in and the docs disclose the exception, so this is a choice for the operator rather than a plain defect.

### [MEDIUM] The test over every row leaves rule 3 unasserted

**Location:** `internal/gatecli/scopekind_integration_test.go`, `checkChangePerLanguage`

**Issue:** The switch has no case for a file of the tier's own language that is not a declared input.
The goal asks for a test over every row so that a new row is covered with no edit.
A new row whose derivation silently returns the empty share for its own files would pass this one.

### [MEDIUM] Two loosened checks have no trailer

**Location:** `internal/langtable/literalscan_enforcement_test.go`, `literalExemptions`; `internal/gatecli/scopekind_test.go`, `checkOtherLanguagesBeside`

**Issue:** Commit `04489d02f` adds the `internal/rustimpact/` exemption and has no body.
The diff also removes the `computeScope` assertion from `checkOtherLanguagesBeside`.
The three trailers of `349d84157` name other tests.
The exemption itself fits its siblings; only the stated cause is missing.

### [MEDIUM] The language-table rule does not cover the extras

**Location:** `pattern/PATTERN-language-table.md`, line 13

**Issue:** The bullet allows two reads: the tier's row, or the hub's own.
`GoExtras`, `ExtrasView` and `CommentLintExtensions` make a call-wide choice from a third place, the first hub language that takes the extras.
The goal asks for that behaviour, so the rule text is what must change.

### [LOW] The five rules do not describe a Go tier under `--card`

**Location:** `docs/languages.md`, "What a change runs in each language"; `internal/gatecli/scope.go`, the `computeScope` comment

**Issue:** `deriveGoPackagesScope` takes the scope from `planparser.CardPackages`, which drops a directory with no Go source.
A card on `db/schema.sql` alone gives the Go tier nothing, where the text says whole.
The behaviour predates the diff, and the claim is new.

### [LOW] Refusals ask for the go scoper

**Location:** `internal/gatecore/marked.go`, `MarkedScoperRefusal`; `internal/gatecli/tiers.go`, `planTierRuns`

**Issue:** Go's extras are on when any of the hub's languages takes them, so a Go tier under another `gate.scoper` is enough.
The advice to change `gate.scoper` would turn every tier that names no scoper into a Go tier.

### [LOW] Docs and comments state the old rule

**Location:** `docs/overview.md`, line 2193, and the places the `fix` lists

**Issue:** They name the hub's own language row where any of its languages now counts.
Three of them say that a hub with no Go tier refuses `--guards` or a marked key.
A hub with `gate.scoper: go` whose tiers are all of other languages still has `GoExtras()` true, since `HubLanguages` always lists `gate.scoper`.

### [LOW] No `Root-Cause` trailer

**Location:** `internal/gateslot/language.go`, `CountsAnotherLanguage`

**Issue:** The goal describes a false pass that exists today and asks for it to be closed.
The commit body of `349d84157` says what changed, but no trailer names the cause.

## Focus verdicts

1. **Fields beside the shares:** pass.
   The guard step, tag tiers, importers, edited tiers and changed files come from the part that takes Go's extras, and each serves Go tiers alone.
   Every kept tier's `whole`, `modules`, `noTests` and `skip` is copied from its own part.
   No shipped row sets `card_as_diff`, so the parts of a card call share one form.
2. **The five rules on every path:** fail for `--card`, see F1, F2, F3 and F9.
   The computed, `--base`, `--tier0-base` and `diff_only` paths apply them; F5 asks whether the last should.
3. **A miscounted tier:** fail through `covers`, see F4.
   The computed, `--base` and `--card` paths run it whole, and no `diff_only` or `--tier0-base` path hands it targets.
   Explicit targets reach it as typed, which is the caller's choice.
   Both pairs the goal names have a flow step in `scopes_integration_test.go` that fails when tier1 is handed the hub's targets.
4. **Go's extras:** pass in `internal/gatecli`, with stale texts in F8, F10 and F11.
5. **No language named, and the test over every row:** the choosing code names none, and the test lists no row by hand.
   Its one gap is F6.
6. **Missing code and card seeds per tier:** `withoutCode` judges each tier by its own row.
   The seeds fail in F1 and F3.
7. **Departures and docs:** the three trailers hold against their replacing assertions.
   Two loosened checks have none, see F7, and the docs overstate in F9 and F11.

## Rejected

- `internal/langtable/counters.go`, `checkCounterOwners`, a row that lists one counter twice: the table is lym's own shipped file, and the message still names the row and the counter.
- `internal/failuretrace/trace.go` and `internal/weaverengine/verify.go` read the module path through the hub's own row: the goal limits the extras to `internal/gatecli`, and neither file is changed by the diff.
- `GoExtras` is true with `gate.scoper: go` and no Go tier, as a code defect: the goal asks for the extras when a tier is Go and does not forbid them here, so only the texts are wrong, in F11.
- The tmux tier texts that speak of a hub under the `go` scoper: `tmuxTierRefusal` reads the tier's own row, and a hub of that kind is still refused as they say.
