---
round: 2
focus:
  - "internal/gatecli/farmfault.go `faultedOnFarm` and its callers: walk each way a farm run can end (no results file with a zero or non-zero exit, a shortage marker in a log that also holds a package or build failure, a runner crash, a slice-pressure stop, two different endings across the attempt and its rerun) and settle whether each is counted as a farm fault or as a judged code failure correctly, in all language tiers."
  - "Settle that a tree which does not build or collect reaches a fixer, and is not halted as a farm fault, when its run goes to the farm (internal/gatecli/farmattempt.go, farmroute.go, tierrun.go, and the halt handling in run.go)."
  - "lymnet/farmserve/golangcachefault.go `goCacheFaultPattern` and lymnet/farmserve/cachefault.go `mendCaches`: which generated files a full root can leave damaged are matched, whether a tree failure can match, and whether what the caller is told about dropped cache entries agrees with what happened."
  - "Texts and comments that describe the unjudged causes, local reruns and `--host local` (docs/gate-farm.md, docs/python-hub.md, docs/typescript-hub.md, internal/gatecli, internal/webstercli/verify.go, contracts/specs/gate-timed-host-spec.md): do they agree with what the code does for a call pinned to the farm."
---
