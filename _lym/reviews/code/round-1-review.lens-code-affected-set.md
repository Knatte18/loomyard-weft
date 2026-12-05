```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: checked what the diff's changes force outside the lines it touches.

**Per change: the set found, covered or not**

- **`gateslot.ScoperRow`, `LookupScoper`, the `Scoper*` constants, `RedFirstUnsupported`/`Overlay`/`Checkout` and `BuildCache` removed.** A search of `.go`, `.md` and `.yaml` files finds no reference left; the only hits are unrelated `areaengine` fields named `GoBuildCache`. Covered.
- **`Config.ScoperRow().GoExtras` replaced by `Config.GoExtras()`.** Callers in `beamcli/dobbyprime.go`, `gatecli/green.go`, `only.go`, `run.go` and `tiers.go` all change. Covered.
- **`buildcache.Trim` now takes a row instead of a scoper name.** Callers in `beamcli/dobbyprime.go` and `cleanupcli/segments.go`, the doc line in `cleanupcli/doc.go` and both test files change. The prose at `beamcli/doc.go:293` and `docs/overview.md:317` and `:939` still says "scoper", which is still accurate. Covered.
- **The farm language moved off the scoper row into a name-keyed map at `internal/gatecli/farmroute.go:137`.** Its callers are `farm.go:139`, `farmchoice.go:245` and `:303`, and `farmroute.go:169`, `:362` and `:510`. No test asserts the mapping. The repository rules PATTERN-language-table and PATTERN-code-conventions forbid a map keyed by language literals. Not covered; see F1 and F2.
- **The scoper refusal's name list now comes from `languages.Names()`.** The row order and names are unchanged, so the refusal text is unchanged. Covered.
- **`NarrowingTrusted` moved to `language.go` and reads the row's narrowing.** The callers in `landingshed` (`finalize_gate_test.go` and the deps wiring) are covered. `pattern/PATTERN-gate-slot.md:141` still says "the scoper's source files outside a fixture directory", which is still true in substance. NIT, F4.
- **The red-first "unsupported" mode is now "the kind none".** `gateslot/redfirst.go`, `gatecli/doc.go` and `gatecli/redfirst.go` are updated. `docs/overview.md:1136` still reads "a hub whose scoper has no red-first mode". NIT, F3.
- **The `owningPackageDir` and `holdsGoFile` signatures changed.** The only callers are in `gatecli/budget.go`. The `holdsGoFile` in `planparser/targetdirs.go:141` is an unrelated function that part 3 covers. Covered.
- **`computeOverlap` and `FixCap` take a table.** Callers in `finalize.go`, `parentalign.go` and the tests change. `landingshed`'s import allowlist in `seam_enforcement_test.go` admits `langtable`. Covered.
- **The shell guard's `sourceFilePattern` became a `var` built from the rows.** `redirectWritePattern` became a `var`. `rows_test.go` admits the import. The PATTERN-leaf-packages background lands the declared text at `pattern/PATTERN-leaf-packages.md:72`. The settings golden changes in 16 lines, and every pair differs only in the order of the alternatives: 112 old-order and 112 new-order occurrences. Covered.
- **Declared PATTERN changes.**
  - PATTERN-language-table: the `PATTERN.md` entry text matches the declaration word for word, and the background exists.
  - PATTERN-leaf-packages: the background line is updated.
  - PATTERN-sole-parsers: the background lists `internal/langtable` and the table file.
  - PATTERN-code-conventions: the Language bullet names the table and PATTERN-language-table.

  All land.
- **Docs.** `docs/languages.md` is new. The `docs/overview.md` module line and the gate paragraph are updated. The glossary line matches the record's text. Covered.
- **Commit messages.** The golden-order claim in a8b9f3301 holds. The commit says the gate reads "the table instead of the scoper table" but does not mention the farm's name-keyed map; the change description does mention it. There is no `Pattern-Departure:` trailer for that map (F1).

**Findings**

- **F1 — BLOCKING, design. `internal/gatecli/farmroute.go:137`.** `farmLanguages` is a production map keyed by the language literals `"go"`, `"none"` and `"dotnet"`. That breaks PATTERN-language-table ("Choosing behaviour by a hub's language: only `langtable`'s rows … code only behind a kind a row names") and PATTERN-code-conventions' Language bullet ("no code path branches on a language literal outside it"; `pattern/PATTERN-code-conventions.md:19`). No commit carries a `Pattern-Departure:` trailer for it.
  - Evidence: `farmroute.go:136-146`, `PATTERN.md:10`.
  - The record defers the farm group to part 2, but the constraint wins. Either carry the farm language on the row now, for example as a farm kind or field read by `farmLanguage`, or record a departure.
- **F2 — MEDIUM, consistency. `internal/gateslot/config_test.go`, the old `TestScoperRows`.** The old test pinned `FarmLanguage` per row: go → go, none → go, dotnet → dotnet, python → empty. The rewrite drops those assertions, and no test of `farmLanguage` replaces them. A search of `*_test.go` for `farmLanguage` and `FarmLanguage` finds nothing. No commit carries a `Loosened-Check:` trailer.
  - Evidence: `4c73905ac:internal/gateslot/config_test.go:162-166` against the new `config_test.go:125-128`.
  - Fix: add the mapping rows to an existing farm-route table test.
- **F3 — NIT, consistency. `docs/overview.md:1136`.** It still says "a hub whose scoper has no red-first mode". The diff renamed that concept everywhere else to the red-first kind `none`, in `gatecli/doc.go:643` and `:679` and `gateslot/redfirst.go:254`.
- **F4 — NIT, consistency. `pattern/PATTERN-gate-slot.md:141`.** It says "the scoper's source files outside a fixture directory". The trust now comes from the language row's narrowing extension and fixture directory, which `gateslot/language.go:214-235` reads. It could say "the language row's narrowing source files".

**Tool calls**

1. Grep of the repository for removed symbols and stale scoper-table wording: my context lacked references outside the diff.
2. Grep of `docs/`, `pattern/` and the package `doc.go` files for scoper prose, plus the `areaengine` hits: needed to classify the hits from call 1.
3. Read of the `gateslot` doc, `PATTERN-gate-slot.md:135-145`, and the import allowlists of `gateslot`, `buildcache` and `gatecli`: needed to check the rule documents describing the changed behaviour.

I created no throwaway repository.
