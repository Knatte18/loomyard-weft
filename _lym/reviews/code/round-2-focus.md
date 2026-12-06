---
round: 2
focus:
  - "internal/gaterun/prebuild.go `prebuildLym`: the source key is computed before `go build` and the binary is indexed under it afterwards. Settle whether a file edited while the build runs can leave a binary of the new content indexed under the old content's key, and whether any later call can be handed it without a build."
  - "internal/farmserve/runner.go (the `attempt.Stamp = gaterun.BuildStamp(request.Revision, request.Modified)` line) and `lymSourceKey` in internal/gaterun: the key hashes `go env -json` bar `GOGCCFLAGS`, the farm builds under a randomly named run directory with a per-run home. Settle whether a farm key can ever repeat across runs, and whether the farm path pays the key's cost without a gain."
  - "internal/gatecli/detachfixer.go `rewriteTreeIdentity` and internal/gatecli/detachrun.go `runRequest`: when the write of the fixer's tree identity fails, settle which identity the re-run reads and whether a green record can be written for content the re-run did not test."
  - "internal/gatecli/test_integration_test.go `TestGateTest_SingleTierRunsUnderItsEnvFlagsAndPrebuild`: the build assertion's record filter was widened at the review base's test. Settle whether it still catches a stray `go list`, and whether a `Loosened-Check:` trailer on a commit of the range names the widening with a measured cause."
  - "docs/research/README.md outcome, docs/research/speed/test-time-remeasure-2026-12-06/report.md preamble and _lym/landing/summary.md: they say a call reads `git status` once. Settle whether a call routed to the farm still runs `git status` a second time through `worktreeTree.Identity` in internal/gatecli/farmattempt.go."
---

Entries name where to look and the question to settle; none pre-states a verdict.
