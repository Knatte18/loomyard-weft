Task: fix-code-correctness lens on the F1 change set (`MachineLandings` seam, `markMachineLandings`, `SeenLandings` kept across a trim start, updated tests).

**Findings**

1. **LOW**. Changed text: `markMachineLandings` in `internal/dobbyengine/cachetrim.go` ("The seen set then holds exactly landed").
   - A transient partial read can mark a landing that was already weighed.
   - `battenRunsWhere` skips a run whose status or seed is unreadable and only logs a Warn, so `MachineLandings` can return a shorter list on one tick.
   - `SeenLandings` is then rebuilt without that slug. When the run reads again on the next tick, it looks unseen and sets `LandedSince`.
   - The effect is one extra trim at the six-hour mark instead of the daily one. Nothing is lost or corrupted, so I did not rate it higher.
   - Keeping seen slugs of runs that vanished for one read would avoid it, but that is an optional refinement.

Traced with a concrete input, no defect found: first read, later read before the tidy early return, trim start keeping the seen set, failure of each call, callers of `DobbyLandings`, the struct comparison in the test, state from before the change, and the test rows.
The first-read case, where a landing present at the baseline must not mark a trim, has no row.

Tool calls: none.
