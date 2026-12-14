---
round: 5
focus:
  - "Card 8 (_lym/plan/08-gitshim-run.md) and internal/gitshim/testmain_test.go, which card 7 landed with a TestMain calling os.Exit(tmuxkit.Main(m)): does card 8 edit that function rather than create it, dispatch the shim marker ahead of tmuxkit.Main (which exits 2 on a positional first argument), and keep both gitkit.HermeticGitEnv and tmuxkit.Main, as PATTERN-test-isolation requires?"
  - "Card 8 against repo-wide guard tests: TestEnforcement (internal/lymcwd/enforcement_test.go) bans --show-toplevel and os.Getwd in production files outside its allowlist, and TestSandboxCoverage_AllModulesCoveredOrExcluded (cmd/lym/sandbox_coverage_test.go) requires a Covers tag or an excludedModules entry for every root command. Does card 8 account for both, and does its new code or command meet any other repo-wide guard it does not account for?"
  - "The shim's reset reading in internal/gitshim/read.go (readReset), landed by done card 7: it returns Pass on two positionals ahead of its unknown-flag refusal, which `git reset --pathspec-from-file <empty file> HEAD~1` reaches. Does the real git move the branch for that call, and if so, does the plan's reset rule require the shim to refuse it?"
---
The third entry concerns a done card, so any fix for it would be a follow-up card.
