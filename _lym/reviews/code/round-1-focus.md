---
round: 1
focus:
  - "internal/tendercli/cli_test.go and the deleted pauseintents_test.go: map every assertion of each removed test to a step of a kept flow, and settle whether each rule is still checked from the starting state it needs."
  - "internal/tendercli/cli_test.go, TestPauseResumeAndRevive_WriteLiftRefuseAndTellOverTheHub: state carried on the shared hub (resumed entries, batten records, commits and pushes, failed-push records, Bolt hold, mail) -- settle whether any earlier or later assertion can now pass because of another step's leftovers."
  - "internal/tendercli/cli_test.go, TestInstallNetworkGate_TellsThePairsSlugAndInstallsNothingOutsideAHub: rows now share one hub -- settle whether each board and process-kind row still depends only on the state it sets, including network operations, live entries, the installed process-wide gate and environment variables."
  - "internal/tendercli/cli_test.go: the answer key says a failed step ends its flow -- settle whether the folded steps do so, or whether a failed step lets later steps run on wrong state."
  - "_lym/landing/summary.md against the Measure section of the decision record: settle whether the stated before and after figures come from the sources it names, and whether each claim about per-step resets, hub builds and why no further fold pays matches the diff."
  - "internal/tendercli test files: comment-convention compliance of the rewritten file header and new comments, and whether the test names still describe what the merged flows check."
---

Seed for round 1. The diff is one commit touching two test files, so the focus falls on what a fold can lose: assertions, isolation between steps, and the accuracy of the change description.
