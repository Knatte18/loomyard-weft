---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- **F1, F2, F4, F6** (commit `618801547`; one group, since they share `internal/langtable/langtable.go`, `languages.yaml` and `docs/languages.md`):
  - F1: `Gate.FarmLanguage` (`farm_language`) is on the language row, set to go, go, dotnet and empty for go, none, dotnet and python.
    `farmLanguages` is deleted, and `farmLanguage` takes the `gateslot.Config`.
    All six callers pass their config, and the two test configs that reach it gain `Languages: langtable.Shipped()`.
    `docs/languages.md` lists the key.
  - F2: `TestShipped_RowsKeepTheGateFactsOfEachLanguage` pins `FarmLanguage` per row.
    Red-checked: setting the none row's `farm_language` to `""` fails the `none` subtest with `FarmLanguage: "go"` vs `""`.
  - F4: the `red_first_shared_build` bullet and the `RedFirstSharedBuild` field comment say what the fact records and that the red-first check does not read it yet.
  - F6: `Parse` decodes once more after the first document and refuses anything but `io.EOF`.
    A `TwoYAMLDocuments` row joins `TestParse_RefusesAMalformedTable`.
    Red-checked: with the refusal disabled the row fails with `Parse() error = <nil>`.
- **F1 follow-up** (commit `b690e4ac1`), from the self-check: `TestFarmLanguage_ShippedRowsNameAFarmLanguage` pins each shipped row's farm language as empty or one of `farmwire.Languages()`.
  Red-checked: `farm_language: dotnte` on the dotnet row fails it with `= "dotnte"; want empty or one of [go dotnet]`.
- **F5** (commit `612082ad5`): `docs/overview.md` names the red-first kind none.
- **F7** (commit `ea299d9e6`): `TestConfig_LanguageRowReads` keeps the go row and the no-such-row row, and its comment drops the none claim.
- **F3**: the description's blast radius reads `hub`, and `lym loom validate-description` passes.
  The description sits under `_lym`, so it is edited in the working tree and not committed.
  It also now names the farm language fact in the `internal/langtable` bullet and in the farm design decision, which no longer says the map stays.

The gate run over `internal/langtable`, `internal/gatecli` and `internal/gateslot` passed (0 failed), and `lym loom lint-comments` passes.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the description's `internal/langtable` bullet omits `farm_language`. Fixed.
- fix-consistency, LOW: the unread-facts decision still reads correctly. No change needed, as the lens says.
- fix-proposal, LOW: `farm_language` is an unvalidated free string, so a misspelt value reaches the farm. Fixed with the test above, since `langtable` cannot import `farmwire`.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
