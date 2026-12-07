The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/claude-statusline-cost/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestOpenLaunch/a_board_writes_the_creel_settings_and_the_append_prompt:
internal/shuttleengine/claudeengine/command_test.go:702: statusLine = {"type":"command","command":"{ read -r due \u0026\u0026 read -r line; } 2\u003e/dev/null \u003c'/srv/lf/txjg/tmp/lym-1001/rrkrf/TestOpenLauncha_board_writes_the_creel_settings_and_the_append_1953050310/006/claude-accounts/stat...

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestOpenLaunch/inside_an_area_the_state_home_prefixes_each_claude_command_and_is_never_exported:
internal/shuttleengine/claudeengine/command_test.go:702: statusLine = {"type":"command","command":"{ read -r due \u0026\u0026 read -r line; } 2\u003e/dev/null \u003c'/srv/lf/txjg/tmp/lym-1001/rrkrf/TestOpenLaunchinside_an_area_the_state_home_prefixes_each_claud1006143752/013/claude-accounts/stat...

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestOpenLaunch/a_row_on_a_directory_linked_to_the_default_one_unsets_it_ahead_of_both_lines:
internal/shuttleengine/claudeengine/command_test.go:702: statusLine = {"type":"command","command":"{ read -r due \u0026\u0026 read -r line; } 2\u003e/dev/null \u003c'/srv/lf/txjg/tmp/lym-1001/rrkrf/TestOpenLauncha_row_on_a_directory_linked_to_the_default_one_un2665247071/013/claude-accounts/stat...

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestOpenLaunch/a_registration_with_no_worktree_told_exports_the_first_logged-in_account's_directory:
internal/shuttleengine/claudeengine/command_test.go:702: statusLine = {"type":"command","command":"{ read -r due \u0026\u0026 read -r line; } 2\u003e/dev/null \u003c'/srv/lf/txjg/tmp/lym-1001/rrkrf/TestOpenLauncha_registration_with_no_worktree_told_exports_the_807028333/012/claude-accounts/statu...

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestOpenLaunch/a_row_naming_a_letter_exports_its_account's_directory_ahead_of_both_lines:
internal/shuttleengine/claudeengine/command_test.go:702: statusLine = {"type":"command","command":"{ read -r due \u0026\u0026 read -r line; } 2\u003e/dev/null \u003c'/srv/lf/txjg/tmp/lym-1001/rrkrf/TestOpenLauncha_row_naming_a_letter_exports_its_accounts_direc972241862/013/claude-accounts/status...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
