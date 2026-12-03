```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's goal points, and each goal point to the changes that build it.

**Decisions** (the decision record holds the board entry alone and has no `Added after Discussion` entries):
- **G1.** The spawn's lock check must not treat a driver that takes its lock late as failed.
- **G2.** Run-Shed must not stay failed: either the spawn waits longer, or Run-Shed adopts a live inner run that holds its driver lock, on resume or on its next step.

**Per change:**
- **C1.** `internal/shedrun/paths.go`, new `StartDriverStartingKind`. Traces to G1: it marks the deadline refusal apart from a hard failure.
- **C2.** `internal/loomcli/start.go:511-514`, the handshake deadline refusal now carries that kind and a new message. Traces to G1. The reworded message is forced by C2, because the old text said the driver had exited, which is false for a late driver.
- **C3.** `internal/loomcli/bootstrap.go:164-167`, doc of `dispositionForHandshake`. Forced by C2.
- **C4.** `internal/battencli/wire.go:527-529,555-556`, `childSpawnError` maps the kind to `ErrChildDriverStarting`, with the doc lines. Traces to G1 and G2. The new `TestChildSpawnError` row in `wire_test.go` is forced by C4.
- **C5.** `internal/battenshed/deps.go`, the new sentinel and the `Spawn` field doc, and `internal/battenshed/doc.go:55-56`. Traces to G2; the doc lines are forced by C6.
- **C6.** `internal/battenshed/innerrun.go:345-347,519-548`. On the new sentinel the row writes no confirmation and yields, and a later pass adopts the driver through the existing `driverAtWork` path. Traces to G2, taking its "on its next step" option.
  - Counting the attempt toward `respawnCap` is forced by C6: without it, repeated yields could stack drivers without bound.
- **C7.** `TestInnerRun_LateDriverIsAdoptedOnALaterCall` (`innerrun_test.go`) and the `ARespawnWhoseDriverIsStillStartingCountsTowardTheCap` case (`innerrun_respawncap_test.go`). Forced by C6.
- **Commits.** `2f0a1bf9c` only rewraps comments from `ef71fd984`, so it is forced by C2 to C6. Neither commit carries a `Pattern-Departure:` trailer, and none is needed.

**Per decision:**
- **G1** is built by C1, C2 and C4, with C3 forced.
- **G2** is built by C4, C5 and C6, with C7 forced. The diff takes the "adopt on the next step" option and leaves the handshake wait unchanged, which the entry's "Either… or" allows.
  - The "on resume" option needs no change of its own: a resumed batten re-enters the same `Call`, whose adopt check (`driverAtWork`, `innerrun.go:476-483`) already exists.

**Findings:** none. Every change traces to G1 or G2 or is forced by a change that does, and both goal points are built.

Tool calls: none; the inherited context held everything this lens needed.
