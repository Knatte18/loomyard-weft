```yaml
lens: code-correctness
outcome: reported
```

I reviewed the code-correctness lens: every function, branch and error path the diff adds or changes, each run with one concrete case. One finding.

**Functions and branches run**
- `runAutonomyStamps.stamp`, with a refused value `maybe`: it calls `level`, which reads `false` with a refusal and tells it, then stamps `"; autonomy: false"`. Same result as the base code. Correct.
- `runAutonomyStamps.level`, with a good value `true` (read is true): the episode entry is deleted and `true` comes back. Correct.
- `runAutonomyStamps.level`, with a read failure that has no refusal (refusal nil, read false): the episode is left as it is and `false` comes back. Correct.
- `Runs` seam, when `DobbyRuns` fails: `DobbyRuns` returns nil and the error, so the loop over runs does nothing and the error is passed back unchanged. Correct.
- `Runs` seam, with an empty listing: no read and no post. Correct.
- `Runs` seam, with a listed run whose pair a land pruned: `TaskSettingChain` skips the missing worktree (`fs.ErrNotExist`) and walks on to the parent and the prime. The read succeeds, so there is no spurious warning or refusal. Correct.
- `Runs` seam, read again in the same tick by `heartbeat` (start, every 10 minutes, and after a failed listing): the episode's `told` entry is still set, so nothing is posted twice. Correct.
- `Runs` seam, with a refused value and the post failing (no live orch strand recorded, or creel down): see F1. Not correct.
- `Runs` seam, on a beam dobby (`geom.Slug != ""`): the worktree only locates the hub, so the chain is the run's own. Correct.

**Findings**

F1. MEDIUM, design. Location: `internal/beamcli/dobbydeps.go:432-438`, the `Runs` seam, together with `tellRefusal` at 188-196.
- **Summary:** while a run's value is refused and the post fails, every dobby tick tries the creel post again, synchronously, and logs an unthrottled `logger.Warn` each time.
- **Why it fails:** `requirePosted` turns "no orch strand is recorded" into an error. `tellRefusal` then deletes `told[slug]`, so the next refused read posts again, and it calls `logger.Warn` directly rather than through an episode set.
- **Why it is new:** before this change the retry fired only when the dobby built one of its own stamped mails, which is rare. Now `drivePasses` calls `Runs` on every scheduling tick. The tick runs at most once a second (`wakeFloor`) while a run is in flight or due a probe, and at least once a minute while idle (`idleCeiling`).
- **Effect:** each refused run with no reachable orch gets one Warn and one creel round-trip per tick, indefinitely. That breaks the warn-once-per-episode convention the dobby keeps elsewhere: `settleEpisodes`, `pruneEpisodes`, and `autonomyFailures` in `hubgeom`.
- **Evidence:** `dobbydeps.go:128-137` and `188-196`; `dobbyengine/passes.go:203`; `dobbyengine/loop.go:25-28`, `658` and `744`.
- **Fix:** log the failed post once per episode through a `logger.EpisodeSet` keyed by slug. Optionally, stop the listing from retrying the post on every tick.

**Tool calls**
- `grep`/`sed` of `TaskSettingChain` in `internal/hubgeom/tasksetting.go`, and of the backoff names in `loop.go`: needed to run the pruned-pair case. The manifest did not cover `TaskSettingChain`'s body.
- `grep` of the sleep cadence constants in `internal/dobbyengine/loop.go`: needed to fix how often a failing post repeats. The manifest read the tick body but not the wake floor or the idle ceiling.
