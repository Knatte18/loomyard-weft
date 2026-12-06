```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the board entry and found no findings.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds the board entry, and it has no `Added after Discussion` entries. The goal points are:
- **G1:** a narrowed session's `lym creel post` must not start the creel daemon in its narrow domain.
- **G2:** a narrowed session's gate call must not start the farm listener in its domain.
- **G3:** a narrowed session must not start a background pusher of another target.
- **G4:** `lym loom peers` from a narrowed session reports each peer as unreadable. The Idea's second way, "refuse … and name the way forward", applies to it.
- **Idea (how):** for each daemon, either start it through the supervisor's launcher or refuse it and name the way forward.

**Per change**
- **C1:** `internal/hubgeom/areaboot.go` adds `NarrowedSession` and `RefuseHubDaemonFromNarrowedSession`, and `RefuseSpawnOutsideArea` now calls the shared check instead of its inline one. Traces to G1 (creel and dobby keep refusing through the shared check) and to the Idea's refusal way. It is also forced by C2 and C3, which need the same check and the pair slug.
- **C2:** `internal/gatecli/pair.go`, where `startFarmListener` now refuses. Traces to G2. It makes the refusal choice, and the way forward is in the message.
- **C3:** `internal/runpusher/start.go` and `doc.go`, where a narrowed session starts only its own pair's pusher. Traces to G3. The board, landing and prime targets count as "another target" under G3, so skipping them is licensed. Keeping the session's own pair's pusher is the in-domain case, which the entry does not forbid.
- **C4:** `internal/loomcli/peers.go`, where `readPeer` and `readRecord` give one reason that names the narrowing and the way forward. Traces to G4.
- **C5:** the `PATTERN.md` `PATTERN-closed-area` line, plus `hubgeom/doc.go`, `runpusher/doc.go` and the `peers.go` package doc. Forced: these rule and package docs describe the behaviour C1–C4 change.
- **C6:** the new `internal/hubgeom/areaboot_test.go` and the new rows in `internal/runpusher/start_test.go`. Forced: they test C1 and C3.

**Per decision**
- **G1:** built by C1. Creel's `spawnDaemon` at `internal/creelcli/spawn.go:64` keeps calling `RefuseSpawnOutsideArea`, which now runs the shared check first (`internal/hubgeom/areaboot.go:85`).
- **G2:** built by C2 (`internal/gatecli/pair.go:418-421`). A gate call that cannot start the listener falls back to running its tiers on this machine (`internal/gatecli/run.go:211-212`).
- **G3:** built by C3 (`internal/runpusher/start.go:124-126`).
- **G4:** built by C4 (`internal/loomcli/peers.go:313-315` and `338-340`).
- **Idea:** one choice, refusal, made consistently in C1–C4. Every refusal or reason names a way forward (`areaboot.go:128-130`, `peers.go:57-58`). No commit carries a `Pattern-Departure:` trailer, and none is needed.

**Findings:** none. No change lacks a goal point to trace to, and every goal point is built by some change.

Tool calls: none. Everything this lens needed was already in the inherited context. I created no throwaway repositories.
