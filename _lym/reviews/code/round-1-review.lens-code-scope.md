```yaml
lens: code-scope
outcome: reported
```

**Lens: code-scope.** I traced the diff's changes to the goal points of the decision record, which has no plan and no `Added after Discussion` entries.

**Decisions (goal points under `## Goal`)**
- **G1:** A lym verb inside a tent never starts a hub daemon itself. The goal lists the creel daemon, the board pusher, the run pusher, the farm listener and the farm start, and its Idea covers any hub daemon.
- **G2:** Such a verb asks an unconfined lym process, such as the dobby, to start the daemon, or fails with a way forward naming `lym beam start`.
- **G3:** lym knows it runs inside a tent from an environment variable that tenter or lym's own launch sets.

**Per change**
- **C1:** `tenting` gains `InsideEnv`, `Inside`, `Confinement.Session` and the `Line`/`LineWithEnv`/`Argv` mark rendering, plus the rows in `TestConfinement_Line` and `TestConfinement_Argv`. Traces to G3.
- **C2:** `shuttleengine.checkTenterStart` sets `Session = true`, and `TestRunner_StartsSessionsInTenter` is updated. Traces to G3.
- **C3:** `claudecli.operatorLaunchInTenter` sets `Session = true`. Traces to G3.
- **C4:** `hubgeom` gains `RefuseHubDaemonInTent` and `RefuseHubDaemonFromSession`, `RefuseSpawnOutsideArea` routes through them, and `TestRefuseHubDaemonInTent` is added. This refuses the creel daemon and the dobby with the `lym beam start` way forward. Traces to G1 and G2. The dobby is not in the goal's list, but the Idea's "never starts a hub daemon" covers it.
- **C5:** The `creelcli/spawn.go` doc line is forced by C4.
- **C6:** `gatecli` refuses at the farm listener sites (`runFarmPair`, `runFarmStart`, `startFarmListener`) and at `startFarmInBackground`. Traces to G1 and G2.
- **C7:** `boardengine.SpawnSync` skips inside a tent and the test gains a row. Traces to G1, and to G2 only through the dobby's tick.
- **C8:** `runpusher.starter.start` skips on `tented` and `TestStart` gains rows. Traces to G1, and to G2 through the tick.
- **C9:** The `PATTERN.md` and `pattern/PATTERN-closed-area.md` changes are forced by C4, C7 and C8 (the rule document they make stale).
- **C10:** The `hubgeom/doc.go` and `runpusher/doc.go` paragraphs are forced by C4 and C8.
- No change traces to nothing: none is unrequested scope.

**Per decision**
- **G1:** Built by C4, C6, C7 and C8, but only in part (F1).
- **G2:** Built by C4 and C6 (refusal with the way forward). C7 and C8 neither ask nor fail; they lean on the dobby's tick (F2).
- **G3:** Built by C1, C2 and C3.

**Findings**

**F1. MEDIUM, scope:** `internal/fabricengine/spawn.go:27` (`SpawnDetachedPush`). G1 is only partly built: the detached pusher that every fabric commit starts still starts inside a tent.
- Evidence: `internal/fabricengine/commit.go:135` calls `spawnDetachedPushFn(read.pushRequest)` on every commit. The guard in `spawn.go:27-36` checks only `FABRIC_SKIP_GIT`, `FABRIC_SKIP_PUSH` and test mode, with no `tenting.Inside()`.
- A tented agent's committing lym verbs reach that call, so a run's pusher still starts inside the tent and ends with the session.
- The goal names "the run pusher". `_lym/landing/summary.md` (Design decisions, last bullet) says this spawn is left out for a follow-up note, but the answer key licenses no such exclusion and no ruling records it.

**F2. LOW, scope:** `internal/boardengine/spawn.go:31` and `internal/runpusher/start.go:172`. Inside a tent the board and run pushers silently return nil or false. They neither ask an unconfined process to start the pusher nor fail with a way forward naming `lym beam start`, which are the two outcomes G2 allows.
- The dobby's tick does restart the prime, board and landing targets and the pairs with parent work (`internal/beamcli/dobbydeps.go:381-403`, `parentTargets` at `:338-357`). The run's own ahead pairs are covered through `hubDobbyDepsStarting` (`StartIfAhead`).
- With no dobby running, nothing starts the pusher and the caller is told nothing.
- The code's reliance on the tick stands in for "asks" without any request being made. This is a partial build of G2, LOW because the tick covers the normal case.

Tool calls:
1. I grepped the callers of `SpawnDetachedPush` and `spawnDetachedPushFn`, and the body of `parentTargets`. My context showed only that function's definition, not who reaches it, and not which pair targets the dobby's tick restarts.

No throwaway repositories were created.
