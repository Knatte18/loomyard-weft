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
---

## Changes

- F1, `internal/farmserve/provision.go`: `(*machine).state` branches on `lang.farm.Toolchain == langtable.ToolchainGoEnv`, and the file imports `langtable`.
- F2, `internal/gatecli`: `farmTable` is deleted, and its call sites in `farm.go`, `farmchoice.go` and `farmroute.go` read `cfg.Languages`.
  The review's unverified premise, that no other test hands a scoperless config to the farm path, was false:
  `farmchoice_test.go` (two configs) and `farmroute_integration_linux_test.go` did, so each now names `Scoper: "go", Languages: langtable.Shipped()`, as `TestFailOnCarriedToolSkips` does.
- F3, `internal/langtable/langtable.go`: `parseFarm` refuses an empty `version_pattern` as empty before it compiles the pattern.
  A regression row `AnEmptyVersionPattern` joins the malformed-table test.
- F4, `internal/farmserve/language_test.go`: the expected list comes from `langtable.Shipped().FarmLanguages()`.
- F5, `internal/gatecli/farmroute_test.go`: `TestFarmBar_ARowWithNoFarmLanguageStaysLocal` is folded into `TestFarmBar` as a row.
  The row field `farm` became `cfg gateslot.Config` so a row carries its own scoper and table.
- F6, `internal/farmserve/dependencies.go`: `receiveDependencies` refuses a stream for a language of the none dependency kind by name.
  No test reaches it, since no shipped row has that kind.
- Self-check follow-up, `internal/gatecli/farmroute.go`: `farmLanguage` drops its scoperless branch, which paired Go with an empty table.
- Gate repair, `internal/gatecli/farmroute_test.go`: the verify gate's gofmt test refused the `TestFarmBar` row struct, whose field alignment the F5 rename of `farm` to `cfg` left stale.
  `lym loom fmt` rewrote it and a separate commit holds the change.

Red-checks, each through `lym gate test` on the three packages, with the code broken and then restored (`git diff` empty afterwards):
- `TestParse_RefusesAMalformedTable/AnEmptyVersionPattern` failed with `Parse() error = <nil>` once the empty check was disabled.
- `TestServedLanguages_AreTheShippedRowsThatOwnAFarmBlock` failed with `servedLanguages() = ["go"]; want ... ["go" "dotnet"]` once `farmLanguages` read only the first farm language.
- `TestFarmBar/a_scoper_whose_row_names_no_farm_language_stays_local` failed once the `farmLanguage(cfg) == ""` case was disabled.

Final gate: `lym gate test --upto 3 ./internal/gatecli ./internal/farmserve ./internal/langtable` passed on tier2 (tier0 and tier1 covered by it).

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: `farmLanguage` kept a scoperless branch beside the removed `farmTable` fallback. Fixed as proposed.
- fix-proposal, LOW: the same `farmLanguage` finding. Merged with the one above; fixed.
- fix-affected-set, MEDIUM: `farmroute_integration_linux_test.go` built a scoperless config the integration tier reads. Fixed as proposed; tier2 passes.

## Disputed

None.

## Deferred

None.

## Rulings

None.
