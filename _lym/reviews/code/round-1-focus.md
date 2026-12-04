---
round: 1
focus:
  - "internal/gatecli/farmroute.go, farmattempt.go and run.go: trace a farm run whose prepended build command fails, times out or goes silent. Settle how its exit code and output pass through the counter, farmRerunCause, the no-verdict and fallback classification, and the report, and whether the outcome matches what the docs and change description claim."
  - "internal/gatecli/farmattempt.go and every consumer of a farm result's duration, rendered commands, log and record: with the build now inside the run, settle whether budget checks and budget re-runs, timeouts, timing history, test counting (vstest over the combined output), green records and carry still read correct values."
  - "internal/gatecli/farmroute.go rerunAfterFarm, build.go and run.go: settle the state of the call's build on every path into the local rerun (build not yet run, already passed, already failed, run here and now failing), including blocking of this and later tiers, slot environment, untracked-file listing, rerun log line and rerun record fields, compared with the ordinary local path."
  - "internal/gatecli run planning and farm routing: settle what happens to each kind of run of a shared_build tier now that farmBar no longer bars it (guard step, vet step, build-only run, --copies, a call whose local build already ran or failed before this tier), and whether any of them reaches the farm without the build it needs or goes there when it should be blocked."
  - "internal/gatecli/farmattempt.go farmRunRequest, internal/farmserve/runner.go and farmwire: settle whether the build runs on the farm as it would locally (dir resolution, env values that contain worktree paths, session-bus and gate-set variables, precedence against the run's overrides, prebuild ordering, toolchain and dependency transfer the build needs) and whether the protocol version bump covers every reader of TierCommand."
  - "Docs and comments across the repository: search for remaining statements that a shared_build tier or the shared build stays on this machine, or that describe the farm run's bound or commands without the build, and check the changed docs, including the research preamble and index, against the code and the repository's own doc rules."
  - "_lym/landing/summary.md and the commit messages of the range: check each behavioural and test claim against the diff, including the Merge danger door and blast radius given the wire format change, and whether the tests changed or added would catch a break in the new farm build and local rerun behaviour."
---

Seed focus for round 1.
The decision record holds only the board entry: let a `shared_build` tier run on the farm, either by sending the build's inputs and building there or by sending the built output.
The diff builds on the farm, so the review's weight falls on how a build-prefixed run behaves in result handling and on the local rerun path.
