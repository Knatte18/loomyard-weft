```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1, F2/F3/F5 fix commits.

One finding.

**MEDIUM** — `internal/shuttleengine/tenter.go`, the new failed-check branch in `checkStart` and its comment "No approval or runnable binary lets a session start in the prime…"

The comment is false on a host without Landlock, and there the new error drops a way forward that would work.

- **Input:** a launch in the prime, on a host lacking Landlock, with a `_tenter/` config that is not yet approved.
- **What happens:** `check` returns `ErrRefused`, so there is no `NotEnforced` report. The new branch returns "…the policy's grant on a checkout's git dir writes, so no session starts under it; way forward: do the prime's work from a host shell, or turn shuttle.tenting off". The approval line is gone.
- **Why that is wrong:** approving would let this start go on. A passing check there reports landlock not enforced, `enforced` is false and the prime is not refused. The `TestTentReach` row `AReplayInThePrimeWithoutLandlockStarts` pins that, and `PATTERN-tent-git-writes` says neither refusal applies there.
- **Possible change:** keep the prime text and add that where tenter lacks Landlock, approving with `confinement.ApproveLine()` lets the start go on. Reword the comment to match.

The review's F3 fix asked for the current behaviour, so this is a flaw in the proposal carried into the comment. The host shell and switch-off routes it names still work.

I traced the other changes and found nothing wrong in them:

- The `%w` wrap still matches `ErrRefused`.
- Code runs clear `primeGitDir`, so they are unaffected.
- `OutdatedAgentPolicyWayForward` is right both with and without a `ConfigDir`.
- The new tests fail with their defects in place; the parent's red checks cover the F1, F3 and F5 breaks.

No tool calls made and no throwaway repositories created.
