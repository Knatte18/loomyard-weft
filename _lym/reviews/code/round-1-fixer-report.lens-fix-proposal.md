```yaml
lens: fix-proposal
outcome: reported
```

Fix-proposal lens: findings on how the proposed changes behave in concrete cases.

**1. LOW — a pause that begins during the second ask is not honoured**
- Changed text: `waitForLaunchClearance`, `internal/shuttleengine/run.go`.
- The order is room, pause, then room again only when the pause held the start. The final room ask can itself wait for minutes or hours.
- A pause that begins during that final wait is never checked, which is the F3 failure reduced to the re-ask window.
- Evidence: the function returns `r.waitForAccountRoom(engine, spec)` directly, with no pause check after it.
- Case: a pause lifts, the room has lapsed, the re-ask refuses, a hibernate starts during that wait, and the launch starts under the pause.
- A loop until a pass sees no pause held would close it.

**2. LOW — `held` counts the unreadable-record notice as a held pause**
- Changed text: `waitWhileCoveredReporting`, where `Notify` sets `held = true`.
- `WaitUncovered` also calls `Notify` for "pause record unreadable, not holding" and then returns nil.
- That sets `held = true`, so the code re-asks for room although no pause held the start.
- The effect is an extra ask, which is harmless and idempotent but not the intended condition.

**3. LOW (unverified) — a failed attempt's run directory is exposed to a long wait**
- Changed text: the per-attempt `waitForLaunchClearance` call in the `start` loop, with `sweepOrphansOpportunistic` now before the loop.
- On a retry, attempt 1's run directory stays on disk and its strand was removed.
- The retry now waits for room, possibly for hours, instead of the 5 s `startRetryDelay`.
- The new comment says no sweep takes the wait's directory for an orphan. That holds for attempt 2's own directory, which does not exist yet.
- Another process's `sweepOrphans` runs with `minAge = 2 * startupTimeout` and may delete attempt 1's directory and capture during that window.
- That would break "each failed attempt keeps its own run directory and capture".
- Unverified: I did not read `sweepOrphans`, so I don't know whether it spares a removed-strand directory younger than some bound.

**4. No finding on F1, F5 or F6**
- F1: `RoleAgent` is set in one place only, `internal/operatoragent/spec.go:82`, so the early return skips only operator agent sessions.
- F5: the doc edits match the behaviour the review described.
- F6: replacing `modelKey("opus")` with the literal `"opus"` is sound.

**Not covered**
- F2's retry path and the resume fallback have no test. The existing test drives only the first attempt.
- Under the rubric, a missing test for a single case is not a finding unless a break there loses data or corrupts state.

Throwaway repositories created: none.

Tool calls (1 of 6):
1. `grep` for `RoleAgent` and `sed`-style read of `sweepOrphansOpportunistic` in `run.go`. My context did not hold other users of `RoleAgent`, nor the sweep's bounds.
