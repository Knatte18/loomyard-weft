```yaml
lens: code-affected-set
outcome: reported
```

code-affected-set: what the diff's changes force outside the lines it touches.

**The affected set, per change**

- **`shedrun.StartParkedKind`, written by `refuseByAct` for start and resume**
  - Covered:
    - `refuseByAct` itself, which every route reaches through `refuseRestart`: `start.go:552`, `start.go:642`, `resume.go:358`, `brokerrun.go:228`, `brokerrun.go:276`.
    - `childSpawnError` and the `TestChildSpawnError` row.
    - `loomcli/doc.go`.
    - The integration test.
  - Not covered:
    - The `lym loom start` help text, `start.go:615-623`.
    - The `lym loom resume` help text, `resume.go:320-327`.
    - `docs/overview.md:1543-1557`.
- **`battenshed.ErrChildParked`, on which the InnerRun row yields**
  - Covered:
    - `spawnWaits`.
    - `battenshed/doc.go`.
    - The `TestInnerRun_SpawnsUntilASpawnIsConfirmed` row.
  - Not covered:
    - The InnerRun `Call` doc comment, `innerrun.go:335-337` and `innerrun.go:361`.
    - The `Spawn` field doc in `deps.go:181-185`.
    - `docs/overview.md:1545-1549`.
- **`parsePiecerVerdict`, the lenient fallback in `readPiecerVerdict`**
  - Covered:
    - `settlePiecer`, the only caller, which needs no change.
    - `dobbyengine/doc.go`.
    - `TestPiecer_RunNotice`.
    - `docs/overview.md:2449`, which says an unreadable verdict is handed on; that is still true.
  - Not affected:
    - The piecer stencil (`contracts/stencils/beam/beam-template-piecer.md`). Its YAML instruction is unchanged and does not conflict.
    - `PATTERN-sole-parsers`. Its background lists only the Ahead-Check verdict file (`pattern/PATTERN-sole-parsers.md:20`), not the piecer verdict.
- **File-length ratchet entry for `innerrun.go` (1275→1273)**: covered.
- **Commit trailers**: both commits carry a `Root-Cause:` trailer. Each names the defect its fix removes. Neither carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and neither needs one.
- **Declared PATTERN changes**: the directive declares none, so there is nothing to check.

**Findings**

1. LOW · consistency · `internal/battenshed/innerrun.go:335-337, 361`
   The `Call` doc comment still names `ErrChildDriverStarting` as the only spawn refusal the row yields on. It says "An error from deps.Spawn other than ErrChildDriverStarting is a hard error, not Stuck". That is now false for `ErrChildParked`, which yields, records no spawn and counts as a respawn.
   Evidence: `innerrun.go:335-337` and `innerrun.go:361` against `innerrun_spawnconfirm.go:46-53` and `innerrun.go:513-543`.

2. LOW · consistency · `internal/battenshed/deps.go:181-185`
   The `Spawn` field doc lists each refusal sentinel a bootstrap can return: `ErrChildNotParked`, `ErrChildDriverBusy` and `ErrChildDriverStarting`. It does not list the new parked refusal wrapping `ErrChildParked`.
   Evidence: `deps.go:181-185` against `battencli/childspawnerror.go` (`case shedrun.StartParkedKind`).

3. LOW · consistency · `internal/loomcli/start.go:615-623` and `internal/loomcli/resume.go:320-327`
   The help text of both commands names every refusal kind they write: `driver_starting`, `owned_elsewhere`, `paused`, `driver_not_parked` and `merge_in_progress`. The new kind `parked` is not named. It falls under the generic line "A run the act rule waits on … is refused with its way forward", which names no kind. `loomcli/doc.go` was updated, but these help texts were not.
   Evidence: `start.go:615-623` and `resume.go:320-327` against `ownercheck.go:233-236`.

4. LOW · consistency · `docs/overview.md:1543-1557`
   The overview's loom section lists each start and resume refusal kind and how batten's Inner-Run treats it. For example, `driver_starting` makes Batten's Inner-Run yield and adopt the driver later, and `paused` is recorded as a stop the pause caused. The new retryable kind `parked`, which batten now yields on, is missing, as is the dobby resume it waits for.
   Evidence: `docs/overview.md:1543-1557`.

No tool call created a throwaway repository.

Tool calls:
1. grep for files naming the `driver_starting` kind, the sole-parsers background's verdict entries and resume's help kinds: to find docs and help listing refusal kinds and check sole-parser coverage, which the manifest lacked.
2. `docs/overview.md` kind and piecer lines, `resume.go:310-332` and `bootstrap.go` kinds: to read the doc and help text that the first call located.
3. `docs/overview.md:1538-1562`, its piecer lines and the sole-parsers list: to read the exact refusal-kind passage and confirm the piecer verdict is not a sole-parser format.
