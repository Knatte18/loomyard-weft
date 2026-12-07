verdict: fixed

## Parent changes

## Fixes

- 5a7253b1e gatecli: fit the red-first help page under the long-page cap — fixes `TestCLIForm_EveryCommand`: the `lym gate red-first` Long page had grown to 2679 bytes against the 2000-byte cap; it now summarises the verb and its exit codes, and the per-scoper selection and judgement stay in the gatecli package doc's "Red-first verb" section, which already held them.
- 30f652a90 test: expect the language line before the tier lines in the gate tiers value — fixes `TestWireHub_LanguageSkills/ListedSkillsAndRenameToolsReachRunBeginAndRecoverDepsAndGateTiersRenderFromGateYaml` (internal/webstercli) and `TestWire_LanguageSkills/a_listed_language_reaches_the_Webster_deps_and_the_darn_writer_after_its_own,_and_a_retired_verify_tiers_still_loads` (internal/loomcli): `gateslot.Config.TiersValue` now opens with the hub's language line (D7), so both tests expect the exact `- language: none, ...` line followed by `- tier0:`, no looser than the old prefix check.
