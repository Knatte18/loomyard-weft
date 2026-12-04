## Goal

```markdown
## Seen (2026-12-03, landing gates on main)

`internal/loomcli` `TestSmokeStatusStrandAcrossDriverSeeds` failed in tier2 of two landing gates, then passed on a rerun of the same head:
`farm-dotnet-exec-denied`'s verify at 20:01 UTC+1 and `stays-local-claim-and-test`'s at 20:47 UTC+1.
Each failure costs a landing a same-head rerun under the parent lock.

## Idea

Find the timing the test or its subtests depend on and make it deterministic.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-04): No test seam: the flake is the test's shared state

Decision: The fix isolates each scenario's lym subprocesses with loggedInAccountEnv, a fresh logged-in HOME and its own XDG_STATE_HOME. Production code is unchanged, so no red-first test can fail on the merge base.

Rationale: Archived verify logs show other loomcli tests' open account reservations held account 1 at the fallback cap, so step/start waited past the 60s verb timeout; the cause lies in the test's shared environment.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
