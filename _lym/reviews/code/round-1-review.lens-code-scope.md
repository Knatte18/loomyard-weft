```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens — trace each change in the diff to the board entry's goal points, and each goal point to the changes that build it.

**Decisions** (goal points of the board entry under `## Goal`; the record has no `Added after Discussion` entries):
- G1 — a creel daemon started by a narrowed session's `lym creel post`: start it through the supervisor, or refuse and name the way forward.
- G2 — a farm listener started by a narrowed session's gate call: same choice.
- G3 — a background pusher of another target started from a narrowed session: same choice.
- G4 — `lym loom peers` from a narrowed session reports each other pair as unreadable (the Seen section; the Idea answers it with a refusal that names the way forward).

**Per change:**
- C1 `internal/hubgeom/areaboot.go`: adds `NarrowedSession` and `RefuseHubDaemonFromNarrowedSession`; `RefuseSpawnOutsideArea` now runs the shared check in place of its inline one. Traces to G1, with the shared refusal that G2 and G3 use. Creel (and dobby) were already refused at the base, so for G1 this is a refactor that keeps the refusal first and the way forward named.
- C2 `internal/hubgeom/doc.go`, `areaboot_test.go`: forced by C1.
- C3 `internal/gatecli/pair.go` `startFarmListener` refusal: traces to G2. A gate call's start failure already falls back to running the tiers locally (`run.go:211-213`).
- C4 `internal/gatecli/pair.go` `runFarmPair` and `farmssh.go` `runFarmStart` refusals: traces to G2. Both verbs start the listener (`pair.go:146`, `farmssh.go:328` through `startFarmOverSSH`). Refusing before any write is the coherent form of that choice.
- C5 `internal/runpusher/start.go`, `doc.go`, `start_test.go`: start only the session's own pair's pusher. Traces to G3.
- C6 `internal/tendercli/deps.go` `PushPair`/`PushPrimeRecords` skip, plus `internal/tenderengine/resume.go` `ErrSpawnSkipped`, `recordSpawn` and `resume_test.go`: traces to G3, since this is a second path that spawns another target's pusher. The tenderengine change is forced by the tendercli one.
- C7 `internal/loomcli/peers.go`: one narrowed reason with a way forward in `readPeer`, and a refusal in `peers show`. Traces to G4.
- C8 `PATTERN.md` closed-area line, `pattern/PATTERN-pair-remote.md` bullet, `docs/overview.md` paragraph: forced by C3–C6, as rule documents the changes would otherwise leave stale.

**Per decision:**
- G1: C1 (the refusal was already in place at the base and is kept). The choice is refuse.
- G2: C3, C4. The choice is refuse, with a local fallback for the gate call.
- G3: C5, C6. The choice is refuse/skip for other targets, with the dobby's tick restarting them.
- G4: C7.

The diff makes one coherent choice, refusal, for every daemon the entry names. The change description's "Design decisions" says why it did not take the supervisor-launcher route. The entry offers either way, so refusal is licensed.

**Findings:** none of class `scope`. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it.

Out of lens, noted only: `boardengine.SpawnSync` (`internal/boardengine/board.go:268`, `events.go:173`) and tendercli's `SyncBoardIfOwed` (`internal/tendercli/deps.go:162`) still start the board pusher from a narrowed session. `runpusher` now refuses the board target, and `docs/overview.md` claims a narrowed session starts "only its own pair's" pusher. That is a consistency question for the affected-set lens, not a scope gap: the board pusher needs only the Bolt checkout, which the `PATTERN-closed-area` text allows.

Throwaway repositories created: none.

Tool calls:
1. `internal/fabricengine/reconcile.go` 240–272 and `internal/fabricengine/anchorchange.go` 595–615: to check whether pusher-spawn paths outside `runpusher`, which the manifest lacked, leave G3 unbuilt for another target. Both spawn the pusher of the pair named by the caller's reconcile or anchor change.
