# Fabric core: pull, replay, bolt, reconcile, parent tips and fast-forward

Every batch recorded `done`, with head `730db41a113b5912572b2fc768e3b92ca01b0696` after the last.
No digest listed a rename.
The scope guard's deviations are informational and are listed per batch below.

## 01 shed-status-bytes-test

Planned work: pin the status file bytes a code-tip settle leaves, and move `StencilSource` and `StencilBaseByStamp` to `internal/stencilsource`.

Scope guard deviations:

- `internal/hubforge/trailers.go`
- `internal/shedengine/takeoverrun_integration_test.go`
- `internal/stencilsource/basebystamp_integration_test.go`

Pattern departures:

- `1: shedengine: pin the status bytes a code-tip settle leaves (fix)`: `PATTERN-fabric-boundary`.
  `plantTransitions` spells the code-tip trailer key as `hubforge.CodeTipTrailerKey`, not as the `fabriclayout` constant the card names, which a non-owner file may not carry.

## 03 run-record-seams

Planned work: widen the run-records paths and status codec seams, run the code-tip settle as a core flow and read the upstream run through the codec.

Scope guard deviations:

- `internal/fabriccli/requiredseams.go`
- `internal/fabriccore/codetipsettle.go`
- `internal/fabricengine/codetipsettle.go`

Pattern departures: none.

## 05 ended-and-finalize-rules

Planned work: move the ended-set and Finalize rules into the core and read run records through the seams.

Scope guard deviations:

- `internal/fabriccore/endedrun.go`
- `internal/fabricengine/replay.go`
- `internal/fabricengine/replay_integration_test.go`
- `internal/shedengine/replayfinalize_integration_test.go`

Pattern departures: none.

## 06 replay-classification

Planned work: run the records replay as a core flow and move its board and heddle tests to their modules.

Scope guard deviations:

- `internal/boardengine/boltreplay_integration_test.go`
- `internal/fabriccore/replay.go`
- `internal/fabriccore/replay_test.go`
- `internal/fabricengine/boltreplayers_integration_test.go`
- `internal/fabricengine/replay.go`
- `internal/fabricengine/replay_integration_test.go`
- `internal/heddleengine/boltreplay_integration_test.go`

Pattern departures: none.

## 07 pull-verdicts

Planned work: run the pull's weft and warp arms as one core flow.

Scope guard deviations:

- `internal/fabriccore/pull.go`
- `internal/fabricengine/boltreplay_test.go`
- `internal/fabricengine/pull.go`
- `internal/fabricengine/pull_integration_test.go`
- `internal/fabricengine/replay.go`

Pattern departures: none.

## 08 bolt-and-hub-pull-verdicts

Planned work: run the Bolt pull and the hub pull as core flows.

Scope guard deviations:

- `internal/fabriccore/hubpull.go`
- `internal/fabricengine/bolt.go`
- `internal/fabricengine/hubpull.go`

Pattern departures: none.

## 09 fast-forward-and-parent-tips

Planned work: run the fast-forward and the parent-tips read as core flows, and move `HeadContains`' kept-answer rule into the core.

Scope guard deviations:

- `internal/fabricengine/parenttips.go`

Pattern departures: none.

## 11 reconcile-verdicts

Planned work: run the reconcile sweep as a core flow.

Scope guard deviations:

- `internal/fabriccore/reconcile.go`
- `internal/fabriccore/reconcile_test.go`
- `internal/fabricengine/reconcile.go`
- `internal/fabricengine/warpbinding_reconcile_integration_test.go`

Pattern departures: none.
