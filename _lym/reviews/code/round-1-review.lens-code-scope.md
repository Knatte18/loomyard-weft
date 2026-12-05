```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the decision record's Goal points (D1–D5, D10, the PATTERN changes and the acceptance criteria). The record holds no `Added after Discussion` entries.

**Per change → the decision it traces to**
- New `internal/langtable` (`langtable.go`, `languages.yaml`, `doc.go`): D1 (one embedded table, sole parser, stdlib plus yaml only, every listed refusal), D2 (files and gate facts per row), D3 (closed kind sets per concern).
- `langtable_test.go`, `leaf_enforcement_test.go`, `testmain_test.go`: the acceptance criteria (shipped rows, refusals, command/counter/results read as unknown keys) and D1 (import cap).
- `gateslot/config.go` (the `Languages` field, `decodeConfig` taking the table), the new `gateslot/language.go` (`Language`, `RedFirstMode`, `goExtrasByKind`, `GoExtras`, `NarrowingTrusted`), and deletion of `gateslot/scoper.go`: D3 (a consumer gets the table from the call that loads its config; extras registry), D5 (`RedFirstMode`/`NarrowingTrusted` start the row reads; narrowing only on go), D10 (scoper table removed). Moving `englishList` is forced by the removal.
- `gateslot/config_test.go` (`TestConfig_LanguageRowReads`, the `equateEmpty` options, `TemplateConfig`): D3 extras-coverage criterion, plus constructor changes forced by D3.
- `gatecli/scopekind.go` and the `computeScope`, `tier0BaseScope`, `narrowDiffOnlyTiers`, `tiers.go` (guards, card vet, `TestUnit`) and `run.go` (`closingLines`) edits: D3 scope registry, including the card build-tag vet under `go-packages` and dotnet's closing text.
- `gatecli/redfirst.go` registry (`readModule` covering the Go module reads in `gomodule.go`): D3 red-first registry.
- `gatecli/green.go`, `only.go`, `run.go`, `beamcli/dobbyprime.go` switching to `cfg.GoExtras()`: D3 gate extras, which the record places in `dobbyprime.go` too.
- `gatecli/budget.go` (`owningPackageDir`, `holdsSourceFile`): D5.
- `gatecli/scopekind_test.go`: acceptance criteria (registry coverage; an extra `whole`/`none` row).
- `gatecli/farmroute.go`, the new `farmLanguages` map keyed by row name: forced by D10. Removing `scoper.go` removed `FarmLanguage`, and the farm group is part 2, out of scope. It traces only as a forced edit; no decision asks for it (Finding 1).
- `buildcache/buildcache.go`, its tests, `cleanupcli/segments.go`, `cleanupcli/doc.go`: D3 build cache registry, with forced callers.
- `shellguard/rows.go`, `rows_test.go`: D5 (every row's shell guard extensions; md, yaml, toml, sh and ps1 stay fixed), D3 (one load through `langtable`), and the PATTERN-leaf-packages change.
- `landingshed/fixcap.go` and the `finalize.go`/`parentalign.go` call sites: D5 (every row's build config; `Makefile` and `gate.yaml` stay fixed).
- `landingshed/mergerecord.go` `computeOverlap`: D5.
- `seam_enforcement_test.go` allowlist: forced by the new import. `finalize_gate_test.go`, `verifygate_integration_test.go`, `fixcap_test.go`, `mergerecord_test.go`, the gatecli test files (`cardtiers`, `cli`, `dotnetscope`, `farmchoice`, `farmdotnet`, `farmroute`, `tiers`): forced, since only constructors and lookups change, which the acceptance criteria allow.
- `claudeengine/testdata/settings-golden.json`: forced by the shell guard's new alternative order. I checked: all 112 changed lines differ only in that order.
- `gatecli/doc.go` and `gateslot/redfirst.go` comment edits: forced, since the old wording named removed symbols.
- `docs/languages.md`, the `docs/overview.md` module line, the glossary line: D10. The overview's `gate.scoper` sentence is a forced doc update.
- `PATTERN.md` and `pattern/PATTERN-language-table.md`, `-leaf-packages.md`, `-sole-parsers.md`, `-code-conventions.md`: the record's PATTERN changes.
- `whole` kind `--card` now calls `readCards` instead of `cardPackages`: this is the D3 scope-registry split. `cardPackages` is `readCards` plus a `planparser.CardPackages` call that cannot fail (`internal/gatecli/scope.go:902-908`), so the refusals stay identical.

**Per decision → the changes that build it**
- D1: `langtable` package and tests; `gate.scoper` validated against the table in `gateslot/config.go:467`.
- D2: `languages.yaml` rows, with values matching the record's lists; `.fsproj` and `.vbproj` are in neither list.
- D3: `scopeKinds`, `redFirstKinds`, `goExtrasByKind`, `trims`, each with a coverage test. Config consumers get the table via `LoadConfig`; the shell guard uses `Shipped()`.
- D4: no row key for command, counter or results; parser tests pin each as an unknown key. `pytest` is already a tier-level counter (`internal/gateslot/tiers.go:126,316`), so nothing needed to change.
- D5: `shellguard`, `fixcap`, `computeOverlap`, `budget` and `language.go` changes.
- D10: `docs/languages.md`, the overview line, the glossary line, `scoper.go` removed.
- PATTERN changes: all four landed.
- Acceptance criteria: each has a corresponding test or doc. None unbuilt.

**Findings**

1. Severity LOW, class `scope`. Location: `internal/gatecli/farmroute.go:136-147`. The diff adds `farmLanguages`, a new map keyed by the row-name literals "go", "none" and "dotnet". No decision asks for it, and the record puts the farm in part 2. It is the forced residue of D10's removal of `scoper.go`; the summary says the follow-up change replaces it. It traces as forced, not as unrequested scope. Whether a language-literal map is acceptable against PATTERN-language-table and PATTERN-code-conventions is for the handler or the affected-set lens; I raise only the trace gap. Evidence: `internal/gatecli/farmroute.go:137`; the decision record's `## Out of scope` ("The farm (part 2)").

No decision lacks a change, and no other change lacks a decision.

Tool calls:
- grep for `pytest` in `internal/gateslot` and `internal/verifyrun`, to check D4's "`pytest-counter`'s counter joins the tier-level set unchanged"; my context did not hold the tier counter set.

I created no throwaway repositories.
