---
round: 1
focus:
  - "internal/gatecli/tierrun.go `runInvocations` and `tierCommandEnv`: the call now passes the raw `env` and each step carries its own env. Settle whether every other caller of `runInvocations`/`runTierCommands`, the farm path and the guard and vet runs included, still gets the tier's env on its command, and whether any path now runs a command under the call's env without the tier's env."
  - "internal/gatecli/tierrun.go `runCommandStep` with `noTestNotice`: the notice and `discoveredBefore` now work per step. Settle whether a covered share's step or the covering step can print a false no-test notice, or lose one it printed before, for an invocation the split divides."
  - "internal/gatecli/tierrun.go `splitCachedCovered`, `soleCachedTier` and `cachedCoveredTiers`: settle whether a package can land in a covered tier's share while holding a test that tier's run does not execute or a test of a tier the run executes, whether a target the invocation names and `{test_targets}` drops can slip back in, and whether `{targets}` stays whole for the covering command as the commit message says."
  - "internal/gatecli/tierrun.go `narrowedSteps`: settle whether every package of the invocation runs exactly once across the steps, whether the all-packages-covered and no-package cases skip the covering command correctly, and whether the covered step's run args, `-skip` of held tests, and green-record data (commands, `greenArgs`, `reusedFrom`) stay right when one invocation makes several commands."
  - "internal/gatecli/tierrun.go `runCommandStep` and `runInvocations` for vstest counters: `startInvocation`, the TRX results directory and `replaceInvocation` now run once per step. Settle whether a step sequence double-counts or drops counts, and whether the early-return on a failing or stopped step keeps the cleanup the old single-command body did."
  - "internal/gatecli/tiers.go `planTierRuns`: settle whether `coveredTiers` holds the right declaration under `tier.NoCarry` or `request.noCarry` changes applied to the covering tier only, and whether a covered tier read from `cfg.Tier` misses a request-level override the covering tier gets."
  - "internal/gatecli/testtargets_test.go against the repository's test economy rule: settle whether the new tests duplicate coverage, assert the split with a value computed the way the code computes it, or leave the behavior that loses test runs or runs a package twice uncovered."
  - "internal/gatecli/doc.go and internal/gateslot/template.yaml: settle whether each claim about the split matches the code, and whether other docs or specs that describe `covers`, `test_cache` or the `{test_targets}` narrowing in this repository need a change the diff leaves out."
---

The task's record holds the board entry alone: let a covering tier reuse the Go test result cache for covered caching tiers,
so Finalize, which runs tier2 alone, stops rerunning tier0 and tier1 tests an earlier gate passed.
Review the five-file diff against that entry.
