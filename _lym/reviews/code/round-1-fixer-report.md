---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The preamble and index entry are rewritten as proposed, but in their own commit, not in one with the code change: the code change was already committed, and F2 shares no file with another finding. Both land in the same branch."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- **F1, F4** (`d74ad9fa8`): added `hubreconcile.MarkReinterpretationsOnFirstWrite`, which `CloneAndWire` calls before its first board config write.
  The walk reuses it, so `applyReinterpretations` is back to its earlier signature and `holdsNoModuleConfig` is gone.
  Rewrote the package doc, the `reconcileHubWide` comment and `pattern/PATTERN-config-layers.md`.
- **F3** (`6671ade7e`): added `TestCloneAndWire_NewHubMarksEveryReinterpretationAndMailsNothing` in `internal/fabriccli`.
  Red-checked before the F1 fix: it ran and failed on a `[reconcile notice]` mail holding the `loom.code.auto_accept` and `orch.remote_control` flags.
  It passes with the fix.
  Kept `TestEnsure_FirstConfigWriteMarksEveryReinterpretationAndMailsNothing`, since a clone that stops before its config write leaves the board it builds.
  Its assertions are unchanged.
- **F2** (`b944ed8bc`): updated the study's preamble `outcome` and its index entry; `status` stays `open`.
- **F5**: rewrote `_lym/landing/summary.md`; `lym loom validate-description` passes.
  The blast radius is now `board`, since the validator takes one word and the marking is no longer in `hubreconcile` alone.
- **Self-check fix**: `fabric reconcile` now marks a config-less board before its hub-wide write, through `writeHubWideConfig` in `internal/fabriccli/reconcilereport.go`.
  Lowered the `fabric.go` file-length ratchet entry from 1034 to 1030, as the guard asked.
  No test drives `fabric reconcile` over a config-less board.

- **Gate repair**: the verify run failed `TestAreaHubRefusal/MachineStartSkipsTheAreaHub` on a `TempDir` cleanup (`directory not empty`), as one earlier run of this round did.
  A diagnostic run showed that the test's `lym machine start` spawns a detached board pusher into the second hub's `_bolt`.
  The test's environment now sets `FABRIC_SKIP_PUSH=1`, and a second diagnostic run showed no pusher spawned or registered.
  The diagnostic lines are removed, and no assertion changed.

Last gate: `lym gate test --tier 1` over `internal/fabriccli`, `internal/hubreconcile`, `internal/hubforge` and `cmd/lym`, 949 passed, 0 failed, 0 skipped.

## Self-check

- fix-code-correctness, LOW, markers left by a failed clone are never committed: disputed, `premise false`.
  `syncBoard` commits every dirty file of the board through `commitDirty`, whose `bolt.Commit` stages all (`internal/boardengine/sync.go`, `internal/fabricengine/recordsgit.go` `commitWeftAt`), and the walk spawns that sync after each hub-wide write.
- fix-code-consistency, MEDIUM, `fabric reconcile` writes hub-wide files without marking: fixed.
- fix-proposal: no findings.

`lym config reconcile --layer default --apply` also writes hub-wide files and does not mark.
It could do so first only on a stopped clone's board, and it is not a recovery step the clone names; left unchanged.

## Disputed

## Deferred

## Rulings
