The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/gate-scope-per-language/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/gateslot.TestLoadConfig_DropsIgnoredEntriesWithAWarning/the_retired_farm_keys_are_kept_in_both_files,_unread_and_warned_of_once_with_their_layer's_unset:


github.com/Knatte18/loomyard/internal/langtable.TestLanguageLiterals_StayInTheTableAndItsAdapters:
internal/langtable/literalscan_enforcement_test.go:154: internal/gatecli/tierlanguage.go:69: holds the language literal "go.mod"; read it from the language table's rows, or move the code behind a kind a row names
internal/langtable/literalscan_enforcement_test.go:154: internal/rustimpact/derive.go:30: holds the language literal "Cargo.toml"; read it from the language table's rows, or move the code behind a kind a row names

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
