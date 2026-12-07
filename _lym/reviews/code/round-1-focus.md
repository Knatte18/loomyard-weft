---
round: 1
focus:
  - "internal/gatecli/build.go `runBuild`/`runBuildOnce`: `e.buildDone` is set by the first attempt. Settle what later opted-in tiers do when the rerun ends in a refusal, and when the context is cancelled during the rerun delay, against the doc comment's statement that a refused build stays undone."
  - "Readers of build run records and run logs: a recovered crash now leaves a failed build record beside a passing `rerun` one. Settle whether summaries, outcome totals, timing or verdict readers, and `buildFailedRun`'s reading of a log that opens with the preface line, treat that pair correctly."
  - "`crashSignalOf` applied to the shared build and to `noTestRanReason`: settle which exit codes of a shell-run command reach it, whether any of them is a fault of the code under build or of a memory or slice-pressure kill, and whether the rerun conditions match those a tier rerun applies."
  - "Answer key's Idea section: settle whether the diff establishes that the crash is the host's rather than something the red-first checkout hands the build, and whether `TestGateRedFirst_Dotnet` now tells a crashed toolchain apart from a wrong verdict on every path that can crash, including a crash in the tier run after a good build."
  - "`_lym/landing/summary.md` and the commit message: check the claims about passing reruns, farm occurrences and behaviour without the fix against what the branch can show."
  - "Documents that describe the shared build or the rerun behaviour outside internal/gatecli/doc.go: settle whether any now states that the build runs once per call and was left unchanged."
---

Seeded from the decision record and a reading of the range's diff.
No finding has been judged.
