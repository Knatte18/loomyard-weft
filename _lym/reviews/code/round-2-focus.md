---
round: 2
focus:
  - "Every caller of the tenter start check (`CheckLine` and `CheckSockets` in internal/tenting, including `checkStart` in internal/shuttleengine/tenter.go, `checkoutReachRefusal` in internal/gatecli/redfirstcheckout.go and `openHostGitAt` in internal/fabricengine/hostgit.go, which webster reset in internal/webstercli/reset.go reaches): when the check is ended by its time limit (`ErrCheckTimedOut`), does the message the reader gets name a way forward that fits, and do the doc comments agree with it?"
  - "docs/research/: for each study whose finding or figure this change acts on or makes stale, including docs/research/area-trial-lyt-steps-4-7.md and docs/research/llm-code-run-unconfined.md, do the report preamble and its entry in docs/research/README.md match the change, as PATTERN-research-preamble asks?"
  - "`runCheck` in internal/tenting/tenting.go: is a start that ends by itself close to the deadline reported with its own result, and is a start killed by the deadline still reported as timed out?"
  - "_lym/landing/summary.md: is each stated duration backed by a measurement, and does the Merge danger section cover every caller the changed limit and error reach?"
---

The entries point at the areas a fix pass is likely to change.
