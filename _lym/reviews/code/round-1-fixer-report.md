---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Made as proposed, except that the preset asks the dev build refusal only where the worktree has a board dir, so a repository outside a hub still meets the preset's own refusal and not one naming a hub that does not exist."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- F2: `writeCloneHubConfig` seeds the repo defaults when the board held no config and the dev build may not write the hub.
  The unverified fact holds by reading: the clone makes the same `ReconcileHubWideAt` call over the prime's anchor as the walk, and a new hub has no prime config file for the walk to fold first.
  `internal/fabriccli/doc.go` is corrected.
  The clone's warning that nothing was reconciled still follows the write, since it also covers the stencils and specs.
- F3: `saveLocked` and `Replayer.Apply` leave the Bolt pages, the latter through the new `KeepsPages` field that `cmd/lym/main.go` sets.
  Read for the unverified facts: the replay's `Dir` is the Bolt checkout itself, and the board sync commits only what changed, so pages left alone are no obstacle.
- F4: `lym config preset` and an applied `lym config reconcile` with no `--layer` refuse; both helps and `internal/configcli/doc.go` say so.
- F5: `tools/deploy` resolves the checkout's links and quotes the stamp by the quote characters the path holds.
  No test was added.
- F6: the stencil scenario gained a step for the refusal; the test ran in parallel, so it no longer does.
- F7, F8: the template comment and the three package docs.
- From the self-check: `internal/heddleengine/doc.go` and `docs/overview.md`.
- The change description at `_lym/landing/summary.md` is brought up to date.

Red-checked, each failing with its covered line broken:

- `TestCommand_CloneFlow`: the new hub's board did not track `beam.yaml` and `loom.yaml`.
- `TestHeddleCLI`: `HEDDLE.md` changed under a dev build's set.
- `TestReplayer/AppliedChangeRendersTheOverviewFromWhatOriginHolds`: the kept overview was rewritten.
- `TestStencilCLI_Scenario/dev_build_refuses_sync`: the sync succeeded and committed.
- `TestConfigOverRealHub`: the own-files row and the preset row each succeeded.
  The preset row first named a language with no preset, which would not have shown the break; it now names `python`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, `internal/heddleengine/doc.go` not saying a dev build renders no page: fixed.
- fix-code-consistency, LOW, `docs/overview.md` listing too few refusing verbs: fixed.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
