---
round: 1
focus:
  - "internal/gatecli/budget.go, budgetRerun and hostBusyShare: does the claim that the probe reads only other work's load hold, given other tiers or copies of the same call that may run concurrently, processes left over from the run just ended, and a farm re-run that falls back to this machine?"
  - "internal/gatecli/hostload.go and judgeBudget: does the busy-share threshold, read in one-second windows outside the re-run, answer the host-load case the Goal describes, and can it excuse a package that is slow on its own?"
  - "internal/gatecli/build.go, runBuild, attemptBuild and rerunCrashedBuild: check each end of the two attempts (cancel during the delay, a rerun that cannot start, memory-cap kill, timeout, log and record naming for the second record, buildDone) and every reader of build records or buildExit that may assume one record per call or the old exit-code mapping."
  - "Shared build on the farm: the rerun is added to the local path. Does a farm-run build that crashes get the treatment the Goal's 'on every hub' decision and the change description claim?"
  - "_lym/landing/summary.md, idle-host measurement: does the absence of a budget notice show that internal/gatecli ran within the 60s default, and do the figures show the command reached the budget check on that package?"
  - "_lym/landing/summary.md, Merge danger: check the door and blast radius against the new rerun-loaded notice kind and host_busy_share field in internal/gateslot, the second build record, and who else reads them."
---
