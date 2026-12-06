```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: re-ran the set searches behind F1, F3 and F6.

**Findings**

1. LOW — F1, `internal/tendercli/deps.go`. The guard covers only `lym tender`'s two spawns. Other pusher spawns from verbs that take another pair's location are unguarded:
   - `internal/battencli/readopt.go:90`, `wire.go:1132` and `wire.go:1622` call `spawnPairPush(taskLocation)` or `spawnPairPush(childLocation)`.
   - `internal/battencli/cleanup.go:89` calls `spawnStatusPush(location, "")`.
   - `internal/pairteardown/followup.go:91` calls `SpawnStatusPush(t.prime, "")`.

   I did not check whether a narrowed task session can reach these verbs. `PATTERN-closed-area` and `docs/overview.md` say the prime's verbs create, start, land and remove task worktrees, so they probably run only from the prime and are out of scope. Under that reading this is not a defect. If any is reachable narrowed, the new `docs/overview.md` and `PATTERN-pair-remote.md` sentences ("starts only its own pair's pusher") overstate what holds.

**Checked, no finding**
- F3: every `startFarmListener` path is now covered.
  - `runFarmPair` and `runFarmStart` refuse up front.
  - The gate call path (`run.go:211`, via `ensureFarmListener`) is covered by the retained check in `startFarmListener` (`pair.go:419`).
  - `startFarmOverSSH` reaches it through `ensureFarmListener`. Its callers are `runFarmPair`, `runFarmStart` and the background `lym gate farm start`, which now refuses.
- F1, own-pair spawns: `loomcli/pawlwiring.go:110` and `fabriccli/spawn.go` use the caller's own location, so they stay in the domain, as the review's Rejected section says.
- F6: the board `SpawnSync` sites (`heddlecli/cli.go:174`, `tendercli/deps.go:159`, `boardengine/ownerset.go:433`, `boardengine/events.go:173`) are as the review described, and the reworded entry is consistent with them.

**Tool calls**
- One grep across `internal` for the pusher spawn functions, the farm listener start functions and `SpawnSync`: the review named only some of these sites.
- One grep in `internal/battencli` for `spawnPairPush` and `spawnStatusPush`: to find which locations those calls pass.

No throwaway repositories created.
