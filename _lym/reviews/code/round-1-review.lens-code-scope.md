```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each goal point of the decision record to the diff's changes, and found one scope gap.

**Decisions.** The record has no `Added after Discussion` entries and no Rulings, so its decisions are the `## Goal` points:
- **G0:** a record of the llm driver's strand state that battenshed reads from a file without starting a process, telling a live driver strand from a dead one.
- **G1:** skip idle probe passes. The dobby also skips probe passes for a live llm driver between its steps.
- **G2:** a late strand after a `none` revived marker. HaltQuiet counts `none` as spent only while the recorded strand state still shows no strand, so a strand that comes up later in the halt and dies is revived once.

**Per change:**
- **C1, the beat writer → G0.**
  - `shedverbs/loopwait.go`: `writeBeat`, `ReadDriverBeat`, `DriverBeatStale`, and the beat writes in `runUntilStop` and `waitLoopEnvelope`.
  - `shedverbs/loop.go` (`LoopSpec.BeatPath`), `loomcli/looparm.go` (`BeatPath`), `shedrun/paths.go` (`DriverBeat`).
  - The beat assertion in `shedverbs/loopwait_test.go`.
- **C2, the beat read in `childDriving` → G1.** Covers `battenshed.DriverBeatLive` and the `battencli/dobbyreads.go` `childDriving` hunk.
- **C3, the beat in `HaltQuiet` → G2.** Covers the `driverBeat` parameter of `HaltQuiet`, `strandSeenSinceNone`, the `none` marker rewrite in `reviveDeadDriver`, the `childHaltQuiet` call site, and the two new rows in `innerrun_halted_test.go`.
- **C4, forced by C2/C3:** the `shedverbs` entry in `battenshed/seam_enforcement_test.go`'s allowlist.
- **C5, forced by C1–C3:** docs and comments.
  - `battenshed/doc.go`, `dobbyengine/doc.go`, `dobbyengine/passes.go`, `shedverbs/doc.go`.
  - `pattern/PATTERN-lym-files.md`, which lists the new `.lym` cache file.

**Per decision:**
- G0: C1, but only partly built (F1).
- G1: C2, partly built (F1).
- G2: C3, partly built (F1).

No change goes beyond what the record asks for.

**Findings:**

- **F1. BLOCKING, class `scope`.** Location: `internal/shedverbs/loopwait.go:120` (`runUntilStop`'s first `writeBeat`), and `:431` (`waitLoopEnvelope`'s `writeBeat`).
  - **Summary:** the beat records whether an `--until-stop` waiter is alive, not whether the driver strand is. It cannot tell a live driver strand from a dead one in the phase G1 targets, and it misses a late strand in G2.
  - **Evidence:**
    - The beat is written only inside `runUntilStop` and `waitLoopEnvelope`.
    - The loop's own lock is `shedrun.LoopLock`, `steps/loop.lock` (`internal/shedrun/paths.go:636`). It is not the run lock (`run.lock`, `paths.go:262`), which `spec.go:157` says shedengine holds around each Step. So inside a loop, the run lock is free only in the short gaps between child steps.
    - Once a waiter delivers its envelope it returns, and nothing beats while the llm driver handles the stop. `childDriving` (`internal/battencli/dobbyreads.go:549`) then reads the live driver as not driving once `DriverBeatStale` (90s) passes.
    - From there the dobby again runs a three-process pass on every probe tick, which is what G1 asks to stop. The probe interval defaults to 30s (`internal/relayengine/paths.go:19`). A live driver handling a stop for longer than 90s is treated exactly as before the change.
    - The change description confirms this as a design decision. Its first design-decision bullet says: "Between two loop runs, while the driver handles a stop, no waiter runs and the beat goes stale."
    - Nothing in the record allows that reduction. Its Decisions section is empty, and it has no Rulings and no `Added after Discussion` entries.
    - G2 has the same gap. A driver strand that comes up in a halt and dies before it runs `--until-stop` writes no beat. `strandSeenSinceNone` (`internal/battenshed/innerrun_haltquiet.go:36`) then finds no beat newer than the `none` marker, so the halt stays quiet and that strand is never revived. G2 asks for the revive to follow the strand state, not the waiter.
  - **Fix:** write a liveness record that covers the driver strand's whole life, not only the waiter's: for example, written by the driver session at stop handling as well, or through a hook that runs while the strand lives. The other option is to get the narrower beat accepted, which takes a parent ruling (class `decision`) recorded through `lym loom decision rule`.

Tool calls:
1. Read `loomcli/looparm.go` `loopSpecFor` and `shedrun`'s `LoopLock`, `RunLock` and `DriverLock`. My context did not show whether the loop lock and the run lock are the same file, which decides when the beat is the only sign of a live driver.

No throwaway repositories created.
