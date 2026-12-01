# Run repository-wide guard tests in the per-card gate call

A `--gate card` call ran its tiers over the card's own packages and planned no guard step.
A card could break a repository-wide `//lym:guard` test and pass its own gate.
The break then surfaced at the batch call or at landing, in front of a fixer without the card's context, sometimes charged to another card.

Closes #328
Closes #341
Closes #348

## What changes

- A `--gate card` call now runs the guard step over the `//lym:guard` tests of the tiers the key lists, and of the tiers those cover.
  A card's break of a cheap repository-wide guard fails its own gate, before its commit.
- A higher tier's guard tests still wait for the `--gate batch` call, because their runs build and vet the whole module.
  `--guards` on a card call restores every guard test.
  The call's stderr line names which guard tests it runs.
- `TestFslinkOnly_NoRawLinkCalls` moves from `cmd/lym/fslinkonly_test.go` to `internal/fslink/linkcalls_enforcement_test.go`, and loses its `//lym:only parent-align finalize` marker.
  The scan now lives in a small test binary, so every task's gate can afford it, and a raw `os.Symlink` surfaces at the card that adds it rather than at landing.
  The scan's logic is unchanged.
  The file carries its own copy of the `osImportName` helper that `cmd/lym/baretemp_test.go` holds, because the scan left package `main`.
  The two copies are a deliberate duplicate.
- The implementer stencil tells the implementer that a guard test can fail on a file no card lists, and to fix it in the card's own change under the guard-test fix rule.
  The batch stencil says the batch call runs the guard tests of its own tiers, and a higher tier's wait for the plan-level verify.
- `loom-plan-spec.md`, `PATTERN-test-speed.md`, `PATTERN-lym-files.md`, the `gate.gates` comment in `internal/gateslot/template.yaml`, the `internal/gatecli` package doc, and the `--card` flag help and `test` long help describe the new behaviour.
  The long help is shortened elsewhere to stay under its byte cap.

## Design decisions

- The guard step keys on a new `scope.guardTiers` field, set only for a card-key `--card` scope without `--guards`.
  `nil` keeps every tier, so all other scopes behave as before.
- The covered tiers come from `runTiers`, factored out of `skippedInside`.
  A kept tier that covers tier0 therefore takes tier0's guard tests too.
- The idea of having plan writing and plan review check prescribed names against the guards is not part of this change.
  The card gate now catches the conflict directly.

## To check by hand

- Covered-tier guard coverage: a kept tier that covers tier0 must take both tiers' guard tests in a card call.
  `internal/gatecli/scopes_integration_test.go` pins this in the `--gate batch runs tier1 …` subtest; confirm it reads as intended.
- Stencil wording: the guard-test fix rule in `contracts/stencils/webster/webster-body-implementer.md` covers the card call and the batch call.
  Confirm the card-call sentence and the batch-call sentence do not contradict each other.
- Run `lym gate test --gate card --card <id>` on a card that touches a pinned set in `cmd/lym` and confirm the guard step runs and reports it.
  No such live run was made.

## Merge danger

**Door:** two-way
**Blast radius:** gate
