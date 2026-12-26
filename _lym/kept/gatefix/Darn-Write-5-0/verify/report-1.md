The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/hub-languages-around-gate/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/planparser.TestCheckExportName/a_handle_with_a_Go_file_as_its_unit_under_a_language_of_no_go_plan_kind:
internal/planparser/exportname_test.go:45: CheckExportName("plan:internal/x/x.go#NewThing") checks = [handle-malformed]; want []

github.com/Knatte18/loomyard/internal/planparser.TestCardTargetDirs/a_.go_path_names_no_Go_under_a_plan_of_no_go_plan_kind:
internal/planparser/targetdirs_test.go:140: CardTargetDirs() under csharp = [{Dir:internal/a DeleteOnly:false NamesGo:true}]; want [{Dir:internal/a DeleteOnly:false NamesGo:false}]

github.com/Knatte18/loomyard/internal/planparser.TestCheckHandleMalformed_FileUnitRule/language_csharp_gates_the_rule_off:
internal/planparser/handle_test.go:205: checkHandleMalformed() = [handle-malformed/1-one: card 1 handle "plan:internal/x/file.go#Foo" names the file "internal/x/file.go" as its unit; a symbol's unit is its package directory (e.g. "internal/x") — a file-unit member spelling can never resolve]; ...

github.com/Knatte18/loomyard/internal/planparser.TestValidate_Findings/verify-package-missing/csharp_Verify_values_are_not_read:
internal/planparser/validate_test.go:870: verify-package-missing findings by card = ["1-json-row-type"]; want [] (all findings [verify-package-missing/1-json-row-type: card 1 Verify: `lym gate test --wait --tier 0 ./nowhere` names ./nowhere, which is no directory on disk and none that card 1 or ...

github.com/Knatte18/loomyard/internal/planglyph.TestGlyphChain_CallerCoverage/a_deleted_package's_import_in_a_later_card's_Go_file_is_not_read_under_csharp:
internal/planglyph/glyphchain_test.go:1142: delete-before-reference sites = ["blocking nested/user/user.go:3"]; want []

github.com/Knatte18/loomyard/internal/planglyph.TestDoneCheckVerdicts_Rules/rename_old_still_blocks_on_a_partitioned_member:
internal/planglyph/donecheck_test.go:156: finding detail = "Rename pair's old side \"internal/greet#Thing\" still resolves — the rename did not happen: looked up \"internal/greet#Thing\", quarry answered ambiguous among internal/greet#Thing (internal/greet/a.go, no constraint), internal/greet#...
internal/planglyph/donecheck_test.go:156: finding detail = "Rename pair's old side \"internal/greet#Thing\" still resolves — the rename did not happen: looked up \"internal/greet#Thing\", quarry answered ambiguous among internal/greet#Thing (internal/greet/a.go, no constraint), internal/greet#...

github.com/Knatte18/loomyard/internal/planglyph.TestDoneCheckVerdicts_Rules/delete_still_blocks_on_a_partitioned_member:
internal/planglyph/donecheck_test.go:156: finding detail = "Delete target \"internal/greet#Thing\" still resolves: looked up \"internal/greet#Thing\", quarry answered ambiguous among internal/greet#Thing (internal/greet/a.go, no constraint), internal/greet#Thing (internal/greet/b.go, no constrai...
internal/planglyph/donecheck_test.go:156: finding detail = "Delete target \"internal/greet#Thing\" still resolves: looked up \"internal/greet#Thing\", quarry answered ambiguous among internal/greet#Thing (internal/greet/a.go, no constraint), internal/greet#Thing (internal/greet/b.go, no constrai...

github.com/Knatte18/loomyard/internal/planglyph.TestDoneCheckVerdicts_Rules/create_over_a_partitioned_member_lands:
internal/planglyph/donecheck_test.go:141: doneCheckVerdicts() = [create-not-done/1-card[blocking]: Create target "internal/greet#Thing" still does not resolve: looked up "internal/greet#Thing", quarry answered ambiguous among internal/greet#Thing (internal/greet/a.go, no constraint), internal/gr...

github.com/Knatte18/loomyard/internal/planglyph.TestDoneCheckVerdicts_Rules/rename_new_over_a_partitioned_member_lands:
internal/planglyph/donecheck_test.go:141: doneCheckVerdicts() = [rename-not-done/1-card[blocking]: Rename pair's new side "internal/greet#Thing" still does not resolve — the rename did not happen: looked up "internal/greet#Thing", quarry answered ambiguous among internal/greet#Thing (internal/...

github.com/Knatte18/loomyard/internal/planglyph.TestDoneCheckVerdicts_Rules/create_ambiguous_is_not_landed:
internal/planglyph/donecheck_test.go:156: finding detail = "Create target \"internal/greet#Thing\" still does not resolve: looked up \"internal/greet#Thing\", quarry answered ambiguous among internal/greet#Thing (internal/greet/a.go, no constraint), internal/greet#Thing (internal/greet/b.go, no ...
internal/planglyph/donecheck_test.go:156: finding detail = "Create target \"internal/greet#Thing\" still does not resolve: looked up \"internal/greet#Thing\", quarry answered ambiguous among internal/greet#Thing (internal/greet/a.go, no constraint), internal/greet#Thing (internal/greet/b.go, no ...

github.com/Knatte18/loomyard/internal/langtable.TestLanguageLiterals_StayInTheTableAndItsAdapters:
internal/langtable/literalscan_enforcement_test.go:158: stale allowlist entry "internal/planparser/exportname.go" matched nothing; remove it

github.com/Knatte18/loomyard/internal/loomshed.TestNewPartsGate/a_Go_file_unit_passes_under_a_hub_language_of_no_Go_plan_kind_and_fails_under_none:
internal/loomshed/partcheck_test.go:160: gate() under hub language "python" = {Passed:false Findings:handle-malformed/core: part "core": the export "plan:internal/x/x.go#Thing" names the file "internal/x/x.go" as its unit, and a file-unit member spelling can never resolve; way forward: name its ...

github.com/Knatte18/loomyard/internal/loomshed.TestValidatePlan_CardChecks/CsharpPlanSkipsTheCheck:
internal/loomshed/gates_test.go:1140: test-tier-unstated findings = [test-tier-unstated/1-first-card[blocking]: card 1 creates internal/x/new_test.go and its Intent lines naming it state no tier; way forward: add an Intent line naming the file and its tier, such as `tier0`, the tier every test f...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
