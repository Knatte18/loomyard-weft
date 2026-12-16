The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/sandbox-verb-host/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/sandboxhub.TestJudge/UnsetOfParentOfGuardKey:
internal/sandboxhub/judge_test.go:150: Judge({Target:lyt Row:config Slug: Payload:loom Flags:[{Name:unset Value:code}]}) = sandbox: the write of loom.code is refused by the rule a --set or --unset only of a key whose longest covering category entry in its module's spec is none, with no entry of ...

github.com/Knatte18/loomyard/cmd/lym.TestSandboxCoverage_AllModulesCoveredOrExcluded:
cmd/lym/sandbox_coverage_test.go:151: module "sandbox" is registered in newRoot() but has no **Covers:** tag in any tools/sandbox/*SUITE.md file and is not on the excludedModules allowlist in cmd/lym/sandbox_coverage_test.go; add a scenario tag or an allowlist entry with a reason

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
