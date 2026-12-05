---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: The farmLanguages map is gone. farmLanguage now takes the config and returns the row's Gate.FarmLanguage, and every caller in farm.go, farmchoice.go and farmroute.go passes the config. The one literal left, farmwire.LanguageGo for a config with an empty scoper, is the fallback the fix asked for and picks no hub's language, since a loaded config always names a row.
  - id: F2
    status: resolved
    answer: TestShipped_RowsKeepTheGateFactsOfEachLanguage pins FarmLanguage per row with the literals go, go, dotnet and empty.
  - id: F3
    status: resolved
    answer: The change description's blast radius now reads hub.
  - id: F4
    status: resolved
    answer: The docs bullet and the RedFirstSharedBuild field comment now say what the fact records and that the red-first check does not read it yet. A grep confirms that no code outside langtable reads the field, and redfirstdotnet.go runs no shared build on it.
  - id: F5
    status: resolved
    answer: docs/overview.md now says a hub whose language row names the red-first kind none.
  - id: F6
    status: resolved
    answer: Parse decodes a second time and refuses anything but io.EOF. The TwoYAMLDocuments row pins the refusal.
  - id: F7
    status: resolved
    answer: TestConfig_LanguageRowReads keeps only the go and no-such-row rows.
---

No new finding. This round is incremental, so a new finding would have to be BLOCKING and sit on a changed hunk, and none does.
`lym gate test ./internal/langtable ./internal/gateslot` ran tier0 and passed, with 432 passed, 0 failed and 1 skipped.

## Focus entries settled

- **Farm language by literal (farmroute.go, farm.go, farmchoice.go).**
  Not a defect.
  No production code in `internal/gatecli` picks the farm language by a language literal or by a map keyed on one:
  every call goes through `farmLanguage(cfg)`, which reads `cfg.Language().Gate.FarmLanguage`.
  The `cfg.Scoper == ""` fallback to `farmwire.LanguageGo` covers a config built in code that names no row.
  `decodeConfig` refuses a scoper that names no row, so a loaded hub never reaches it.
  A grep for scoper literal comparisons in production finds only `internal/planparser/verifymodule.go:192` (`case "go":`).
  That site belongs to the plan sites, which the board entry puts out of scope for part 3.
- **The new row fact (`farm_language`).**
  The parser is strict: the `farm_language` key is part of the `KnownFields` decode, so a misspelt key is refused.
  `languages.yaml` sets it on every shipped row, with python's set to `""` explicitly.
  The row-facts test pins it with literal expectations, and `docs/languages.md` lists it in the `gate` group.
  `langtable` cannot check the value against farmwire's language set, since its imports are capped.
  `TestFarmLanguage_ShippedRowsNameAFarmLanguage` covers that check for the shipped rows.
- **A second YAML document.**
  Refused: `Parse` decodes again into a throwaway value and errors unless that decode returns `io.EOF`, and a test row pins the refusal.
- **The `red_first_shared_build` wording.**
  The docs bullet and the field comment both say the fact records that the tests run from built output, and that the red-first check does not read it yet.
  A grep finds no reader outside `internal/langtable`, so the text matches what the code does.
