```yaml
lens: code-scope
outcome: reported
```

My task was the code-scope lens: trace each change in the diff to the goal point that asks for it.

**Goal points** (the record has no `Added after Discussion` entry)
- G1: one scope per language, and each tier gets its own language's targets.
- G2: the study's five rules, in order, with the source of another hub language skipped before landing.
- G3: declared further inputs.
- G4: `lacksCode` and the card seeds are judged per tier.
- G5: a tier with no scoper and another row's counter runs whole, proven for Go with Python and C# with Python.
- G6: Go extras are on when any tier is Go, and act on Go tiers only.
- G7: landing still runs every tier whole.
- G8: holds for any combination of languages, no language named in the choosing code, and a test over every row.

**Changes and the goal point each traces to**

| Change | Traces to |
|---|---|
| `deriveTierShares`, `joinShares`, `ViewOf`, `languageClosingLines` | G1, G8 |
| `PathRules`, `OtherLanguageFile`, and the skips in `impactset`, `rustimpact`, `dotnetscope`, `importscope`, `noneScope` | G2 |
| `UnderManifest`, `outsideGoModules` | G2 |
| `diffbases.go`, moved out of `scope.go` | forced by G2 and G3 |
| `input_paths`: tier key, checks, `inputTiers`, `withCardInputTiers`, watch, diff_only and tier0-base handling | G3 |
| `nocode.go`, `noCodeTiers` | G4 |
| `CardSeeds`, `seedOfOtherLanguage`, `Seed.Language`, plan read once in `deriveTierShares` | G4 |
| Row key `counters`, `CounterOwner`, `CountsAnotherLanguage`, `miscountedScope` | G5, G8 |
| `ExtrasView`, `TakesGoExtras`, `noGoExtras`; guard, only, nested, green, vet and comment lint call sites | G6 |
| `narrowOwnDiffOnlyTiers` per language, `tier0BaseScope` through a view | G1; conflicts with G7 (finding 2) |
| `Config.AllInert` removed | forced, no caller left |
| `rustimpact` literal exemption, `goModFile` and `manifestFile` constants | forced by G2 |
| `inertLine` wording, `gatecore` tests, rig and fixture edits | forced |
| `docs/`, `doc.go`, `template.yaml`, `pattern/PATTERN-language-table.md`, study preamble and index | forced |
| Every-row test, scopes flow steps, `checkLanguageViews` | G5, G8 |

No change is untraced.

**Goal points and what builds them**
- G1, G3 and G4 are built.
- G2 is built for diffs, but not for the Go `--card` form (finding 3).
- G5 is built, except through `covers` (finding 1).
- G6 is built, except when no tier is Go (finding 5).
- G7 is kept for tiers that ran whole before, except `diff_only` and low-risk narrowing (finding 2).
- G8 is built, but its test leaves one case unasserted (finding 4).

**Findings**

1. **MEDIUM, design, `internal/gateslot/tierchecks.go:26`**
   - Summary: a tier with no scoper and another row's counter can still be dropped without running, through `covers`.
   - The check compares `scoperOf` only. In a Go hub, a go-json tier1 with `covers: [0]` over an unscoped pytest tier0 therefore loads.
   - `dropCovered` (`internal/gatecli/tiers.go:552`) then drops tier0 before `deriveTierShares` looks for miscounted tiers, so no pytest runs and no line names the missing scoper. The reverse pair drops the Go tier.
   - G5 says such a tier runs whole. `internal/gateslot/doc.go` says it "belongs to no language's tiers" and that a tier covers only tiers of its own language.
   - Fix: refuse the pair in `checkTiersTogether`, comparing the language each tier's counter reads, with a row in the existing config load table.

2. **MEDIUM, scope, `internal/gatecli/scope.go:764`** (also `narrowTiersByDir`, `scope.go:813`)
   - Summary: the skip of another language's source also applies at landing.
   - The operator allowed the skip "before landing", and the study relies on landing to catch what rule 4 misses.
   - On `finalize`, a `diff_only` tier, or every tier of a low-risk change, now skips foreign source through `pathRules`. Such a file used to make the derivation fall back to whole.
   - `narrowDiffOnlyTiers` (`scope.go:702`) now also narrows tiers of languages other than the hub's, which used to run whole at landing.
   - The docs disclose the narrowing (`docs/languages.md`, "bar a tier it narrows"), but the goal does not license it.
   - Fix: on a key of scope `all`, treat a foreign file the language cannot place as one that runs the tier whole.

3. **MEDIUM, design, `internal/gatecli/scopekind.go`, `deriveGoPackagesScope`**
   - Summary: Go tiers under `--card` do not follow rules 1 and 5.
   - The scope comes from `planparser.CardPackages` alone, which gets no `pathRules`. `internal/planparser/targetdirs.go:173` drops any target directory that holds no Go file and names none.
   - A card naming only `db/schema.sql`, outside every package, therefore gives the Go tier no package, and it runs nothing. Rule 5 says whole, and the other languages' tiers do run whole on that card.
   - An inert file inside a package directory still selects that package, against rule 1.
   - The dropping predates the diff. But `docs/languages.md` and the `computeScope` comment (`scope.go:270`) now state the five rules for the `--card` form too.
   - Fix: apply the rules to the files the cards name for Go tiers, or state the exception in both texts.

4. **MEDIUM, design, `internal/gatecli/scopekind_integration_test.go`, `checkChangePerLanguage`**
   - Summary: the every-row test asserts nothing about a tier whose own language's file changed.
   - The switch has no case for `change.owner == row.Name` when the file is not a declared input. That is rule 3, the narrowing itself.
   - A new row whose derivation drops its own files, or returns another language's targets, would pass. G8 asks for this test to prove the property for a new row with no edit.
   - The test also drives only the `--base` form.
   - Fix: add a case to this switch that asserts something about the tier's own share, such as that every target in it is of its own row.

5. **LOW, design, `internal/gateslot/language.go:121`**
   - Summary: `GoExtras` is true when `gate.scoper` is `go` but no tier is Go.
   - `HubLanguages` always lists `gate.scoper` first, so a Go-scoped hub whose tiers all name python, or are all unscoped pytest tiers, still takes the extras. G6 says they are on "when any tier is Go".
   - `internal/gatecli/doc.go` and the `computeScope` comment say a hub with no Go tier refuses `--guards` and marked keys, and this hub does not.
   - Fix: require a tier for which `TakesGoExtras` holds, or correct those texts.

**Tool calls** (3 of 6)
1. grep of `Covers` and `scoperOf` in `config.go`, `tiers.go` and `language.go`: the `covers` language check was not in my context.
2. grep of `Covers` across `internal/gateslot`: the first grep did not show where the check lives.
3. `internal/gateslot/tierchecks.go`: to read that check, which my context lacked.

I created no throwaway repository.
