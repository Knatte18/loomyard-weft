```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the fix change set.

Findings whose set I left unchecked: none (F1, F2, F5, F6 and F7 searches rerun; F3 and F4 are single sites).

1. **MEDIUM**: `internal/fabricengine/spawn.go`, the new tent skip in `SpawnDetachedPush`, leaves its twin comment false.
   - `internal/fabriccli/fabric.go:1031` still says: "The new pair's detached push is gated by FABRIC_SKIP_GIT and FABRIC_SKIP_PUSH alone, as every detached push is."
   - Every detached push is now also skipped inside a tent.

2. **LOW**: same change; a tent skip is reported as a spawn.
   - `SpawnStatusPush` returns `Spawned: true` whenever `SpawnDetachedPush` returns nil (`spawn.go`, `fabriclayout.SpawnResult{Request: req, Spawned: true}`).
   - So `AnchorChange.Finish` (`internal/fabricengine/anchorchange.go:615-619`) appends `KindPushSpawned … "detached"` inside a tent, where nothing was spawned.
   - The skip-env path already behaved this way; the fix adds a second, ordinary route to it.

F6: every package I checked whose tests expect a spawn or a daemon start (`cmd/lym`, `areacli`, `adoptcli`, `battencli`, `beamcli`, `hubreconcile`, `runpusher`, `fabricengine`, `fabriccli`) has a `tmuxkit.Main` TestMain file, so the `tmuxkit` unset reaches them in the tiers that compile that file. `hubgeom`'s tier0 test is covered by its own `t.Setenv`.

No throwaway repositories created.

Tool calls:
- grep for the `RefuseHubDaemon*` callers and tent wording: my context lacked the repo-wide sites after the change.
- grep for detached-push and `PusherCommand` mentions: my context held no docs or comments outside the files read.
- grep of tests that expect spawns or daemon starts: my context held only the `gatecli`, `hubgeom` and `boardengine` ones.
- grep for docs describing daemon starts: my context held only `overview.md` and `creelcli` spans.
- read of `fabric.go` around line 1031, plus a TestMain and `FABRIC_SKIP_PUSH` grep: neither was in my context.
