---
round: 4
entries:
  - key: gitshim-testmain-already-exists-drops-tmuxkit
    status: closed
    finding: F19
    reason: "No fix commit yet; the uncommitted diff of _lym/plan/08-gitshim-run.md moves TestMain from Create to Edit and has it dispatch the shim marker before tmuxkit.Main, else HermeticGitEnv then os.Exit(tmuxkit.Main(m)), header comment included; validate-plan is ok."
  - key: gitshim-run-guard-tests-unaccounted
    status: closed
    finding: F20
    reason: "No fix commit yet; the uncommitted diff of _lym/plan/08-gitshim-run.md reads cwd with lymcwd.Getwd (under Uses), lists enforcementAllowlist and excludedModules under Edit with the asked keys and reasons, and keeps --show-toplevel; validate-plan is ok."
---
