```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the diff's changes force outside the lines it touches.

**Affected set, per change:**
1. **`RefuseSpawnOutsideArea` message rewritten to call `RefuseHubDaemonFromNarrowedSession`.** Callers are `creelcli/spawn.go:64` and `hubgeom/dobbygeom.go:193`; both wrap or return the error, so nothing reads the text. Tests: `areaboot_linux_test.go:41` asserts only the `lym area init` refusal, not the old text. Docs: `areaengine/doc.go:62` and `hubgeom/doc.go:28-32` still hold. **Covered.**
2. **New `NarrowedSession` and `RefuseHubDaemonFromNarrowedSession`.** Callers are in gatecli, runpusher, tendercli and loomcli, all in the diff. `hubgeom/doc.go` names both. **Covered.**
3. **Farm listener refusal** (`startFarmListener`, `runFarmPair`, `runFarmStart`). Callers: `run.go:211` prints the cause and runs the tiers on this machine; `startFarmOverSSH`, `farmssh.go:328`, wraps it as an error; `startFarmInBackground` spawns `lym gate farm start`, which refuses on its own. `docs/overview.md:1114-1115` names it. **Covered.**
4. **runpusher narrowed gate** (`starter.start`). Every caller (loomcli `wiring.go` 231 and 1447, `landingdeps.go:1148`, battencli `commitstatus.go`, `wire.go`, `land.go`, `catchup.go`, beamcli dobby ticks) treats false or nil as "nothing started". Docs: `runpusher/doc.go`, `PATTERN-pair-remote.md:25`, `docs/overview.md:1115`. Push spawners that bypass runpusher: `boardengine.SpawnSync` (`board.go:268`, `events.go:173`, `ownerset.go:433`, `heddlecli/cli.go:174`, `tendercli/deps.go:162`) and `fabricengine.SpawnDetachedPush` (`commit.go:135`). **Not covered:** see F1.
5. **tendercli `PushPair` and `PushPrimeRecords` return `ErrSpawnSkipped`; `recordSpawn` drops it.** Readers: `ResumeReport.Spawned` and `SpawnFailed` docs (`resume.go:46-49`), the `spawnOwed` doc (`resume.go:264-271`), the `Deps` field docs (`report.go:111-119`). `SyncBoardIfOwed` is left unguarded. **Partly covered:** see F1 and F2.
6. **loomcli peers narrowed reason.** The verb's help text says peers lists "what could not be read", which still holds. Stencils `darn-template-write.md:50` and `raddle-template-agent.md:30` tell narrowed agents to run `lym loom peers`. They still get `parent_commits` and a per-peer reason with a way forward, so no stencil change is forced. **Covered.**
7. **PATTERN.md `PATTERN-closed-area` line.** The declared text lands as written in the diff (`001-root.diff`). **Covered.**
8. **Commit messages.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers; the bodies of `bd71e43` and `7e7809f` match the diff. **Covered.**

**Findings:**

- **F1 — MEDIUM — consistency — `docs/overview.md:1115`, `internal/runpusher/doc.go` (diff hunk), `pattern/PATTERN-pair-remote.md:25`, `internal/tendercli/deps.go:158-163`.**
  The diff states three times that a narrowed session starts only its own pair's background pusher and leaves every other target to the dobby's tick. That holds only inside `runpusher.Start`. The board's pusher is still started from a narrowed session, through paths the diff leaves untouched:
  - `boardengine.board.go:268`: every board write calls `spawnSync`.
  - `events.go:173`: event appends start it through `SpawnSync`.
  - `tendercli/deps.go:162`: `SyncBoardIfOwed` is unguarded, while `PushPrimeRecords` beside it is guarded.
  
  Two further inconsistencies:
  - `runpusher` refuses the board target (`start.go`, narrowed check: `!t.Pair`), yet the new `PATTERN-closed-area` text allows a daemon that needs only the pair and the Bolt checkout. The board pusher needs only Bolt.
  - Within tendercli, the prime-records push is skipped but the board sync is not.
  
  Fix, either way:
  - make the docs, the `PATTERN-pair-remote.md` bullet and the runpusher doc say that the board pusher may start from a narrowed session, since it needs only the Bolt checkout, and stop refusing `KindBoard` in runpusher; or
  - guard `boardengine.SpawnSync` and `SyncBoardIfOwed` the same way.
- **F2 — LOW — consistency — `internal/tenderengine/resume.go:264-271`, `internal/tenderengine/report.go:111-117`, `internal/tenderengine/resume.go:46-49`.**
  The `spawnOwed` doc still says "A seam error is recorded under SpawnFailed", and the `Deps.PushPair` and `PushPrimeRecords` docs describe only spawning. Neither names the new `ErrSpawnSkipped` contract, which a seam may now return and which is recorded nowhere. `SpawnFailed`'s field doc ("the spawns that failed or could not be judged") likewise does not say that a deliberately skipped spawn is left out of both lists. Update these docs, or keep the contract only on `ErrSpawnSkipped` and make `spawnOwed`'s sentence exclude it.

Tool calls:
1. Grep for narrowed-session wording across docs, contracts, plugins and pattern, plus `board.go`, `events.go` and the `commit.go` `pushRequest` lines: needed to find docs and other push spawners outside the manifest.
2. Grep tests for the old refusal text, and docs and stencils for peers and narrowed pusher wording: needed to find readers of the changed outputs.
3. Read the saved output of call 2 and the `restrict_linux_test.go` match: the output was truncated.
4. Read the stencil passages that run `lym loom peers`: needed to judge whether the stencils' wording is forced to change.
5. Grep the tenderengine `Deps` and report field docs for the push seams: needed to check the docs of the `ErrSpawnSkipped` contract.

No throwaway repositories were created.
