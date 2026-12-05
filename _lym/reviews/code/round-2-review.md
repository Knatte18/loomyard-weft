---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "(*machine).state in internal/farmserve/provision.go now tests lang.farm.Toolchain == langtable.ToolchainGoEnv; no production line in farmserve or gatecli branches on farmwire.LanguageGo any longer."
  - id: F2
    status: resolved
    answer: farmTable is gone; farm.go, farmattempt.go, farmchoice.go and farmroute.go pass cfg.Languages, and no production file in internal/gatecli calls langtable.Shipped(). farmLanguage reads the config's row alone, and the tests that built a scoperless config now name the go scoper and the shipped table.
  - id: F3
    status: resolved
    answer: parseFarm refuses an empty version_pattern as empty before it compiles the pattern, and TestParse_RefusesAMalformedTable holds the AnEmptyVersionPattern row.
  - id: F4
    status: resolved
    answer: The expected list now comes from Table.FarmLanguages, whose literal [go dotnet] langtable's TestShipped_FarmBlocksOfEachFarmLanguage pins, and the test keeps its per-language block check and the none check.
  - id: F5
    status: resolved
    answer: The standalone test is gone; TestFarmBar carries a gateslot.Config per row and holds the extra-scoper row with the existing reason text.
  - id: F6
    status: resolved
    answer: receiveDependencies refuses a none-kind language by name right after the languageOf lookup, before os.Mkdir of the staging directory.
---

No finding this round.
Every prior finding is resolved by the fix commits `455a7246c` through `3f7ab96e6`,
and `go vet` of `internal/farmserve`, `internal/gatecli`, `internal/langtable`, `internal/farmlisten` and `internal/farmwire` passes.

## Focus verdicts

- **Language literals in farmserve and gatecli production files.**
  The only production branch on a language in the changed files is `(*machine).state`, which now tests the toolchain kind `langtable.ToolchainGoEnv`, a kind the row names.
  `farmwire.LanguageGo` has no production reader left; only `internal/testkit/farmkit` and tests use it.
  `defaultGoBinary` in `internal/gatecli/cli.go` is untouched by the diff.
  Not a defect.
- **Production reads of `langtable.Shipped()` in gatecli.**
  None remain.
  Every farm site reads `cfg.Languages` of the loaded config, and `gateslot`'s load refuses an unknown scoper, so a loaded config always has a row.
  Not a defect.
- **`parseFarm` refusals.**
  Each message names the field and the value it refuses: an undeclared kind, an empty or nameless program list, an empty `version_pattern`, a pattern that does not compile with its compile error, a `program_path` outside a distribution, a run setting with no name, and an unknown placeholder.
  Not a defect.
- **`receiveDependencies` for a none-kind language.**
  The `DependenciesNone` check returns a refusal naming the language before `os.Mkdir(staging, ...)`, so no directory is made.
  Not a defect.
- **Independence and redundancy of the added tests.**
  `TestServedLanguages_AreTheShippedRowsThatOwnAFarmBlock` takes its expected list from `Table.FarmLanguages`, which `servedLanguages` also reaches.
  The test exists to show that farmserve serves the table's farm languages, and its oracle is the table's own API, whose output a literal pins in `internal/langtable`.
  Its block comparison and the `none` check add assertions the code does not compute the same way, so it is not a tautology.
  The `TestFarmBar` extra-scoper row is a row of the table test, not a narrow duplicate.
  The `AnEmptyVersionPattern` row is a row of the existing refusal table.
  Not a defect.

## Rejected

- The change description, `_lym/landing/summary.md`, still says `farmwire.LanguageGo` stays because the Hello's Go-only version list and a scoperless gate config name it.
  It also says a scoperless config now reads the shipped table for Go's block, and it names a test, `TestFarmBar_ARowWithNoFarmLanguageStaysLocal`, that the F5 fix folded into `TestFarmBar`.
  The F1, F2 and F5 fixes made these claims false.
  The same F1 fix leaves the doc comment of `LanguageGo` in `internal/farmwire/dependency.go` naming a role that no production code gives it any longer.
  This incremental round raises only BLOCKING findings on a changed hunk, and neither defect is BLOCKING.
  The change description is not in the diff, and `internal/farmwire` is not among the changed files, so neither is raised here.
  The writer should correct both before Finalize.
- `ramRoot.cacheItems` and `languageCacheDirNames` walk the served languages, not the distinct kinds.
  A future row that reuses a kind another farm language already names, such as a second `go-env` row, would list that kind's cache items and directories twice.
  No shipped row does so, the code is not on a changed hunk this round, and the defect is not BLOCKING, so it is not raised.
