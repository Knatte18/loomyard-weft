---
round: 2
focus:
  - "internal/beamcli/dobbydeps.go, runAutonomyStamps.tellRefusal, reached from the Runs seam that the dobby calls on scheduling ticks and heartbeats: when the refusal post keeps failing (no orch strand recorded, creel down), how often is a warning logged, is the post still retried until it succeeds, and does a later failure after a success warn again?"
  - "internal/beamcli/dobbydeps.go, runAutonomyStamps: with the Runs seam and the stamped mails both reading through it, possibly concurrently, is its shared state (the told entries and any failure-episode tracking) kept consistent across a failed post, a successful post and a later good read?"
  - "internal/beamcli/dobbynoticestamp_integration_test.go, TestHubDobbyDeps_RunListingPostsARefusedAutonomy: would the test fail if the run listing and the stamped mails did not share one refusal episode, so that repeated listings or a later stamped mail posted a second refusal?"
  - "_lym/landing/summary.md: does what it says about when the dobby lists its runs, and so checks each listed run's value, match the callers of the Runs seam in internal/dobbyengine (loop.go and passes.go)?"
---

The entries cover the code and the change description that this round's findings touch, which a fix would turn into text no fresh reviewer has seen.
