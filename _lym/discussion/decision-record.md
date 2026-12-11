## Goal

```markdown
farmPrograms in internal/gatecli/farmroute.go counts a configured language's programs as carried when farmDependencies read its dependencies. But the farm run's PATH comes from RunRequest.ExtraToolchains, which internal/farmlisten/socket.go sets from the listener's Provision.Extras (built in internal/gatecli/farm.go farmExtraToolchains). That leaves two wrong cases. A hub with a readable package-lock.json whose listener provisioned no node still fails a pass on a node skip. And a hub with no lock no longer catches a provisioned toolchain that went missing on the farm. Judging carried programs from the toolchains the run actually got would close both. That may need the lease grant or run result in farmwire to carry the list back to internal/gatecli. The run farm-node-carried-without-lock kept the dependency-read signal its board entry prescribed.

The arbiter of run farm-node-carried-without-lock left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: Keep the code: the board entry's Idea prescribes the dependency read as the carried-toolchain signal, and the gap it leaves (a readable lock with no provisioned toolchain, or a missing lock hiding a lost toolchain) is accepted for this task.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - carried-extra-toolchains-wiring-untested (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
