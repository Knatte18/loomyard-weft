---
dispositions:
  - id: F1
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Fixer-report, round 1

F2 and F3 are `decision`-class and went to the parent; this report leaves them out.

## Changes

- **F1** (`internal/shedadapters/bouncer.go`, `bouncerdecision.go`): `operatorSettles` and the `decideVerbs` operator line now name a `beam.autonomy` value that does not read as a third cause, through a new `autonomyLevelKeyName`.
  The `TestBouncer_HardCapAwaitsOperator` rows that build the hook as true gain an assertion on the Reason.
  Red-check: with the clause removed from `operatorSettles`, every marked row of that test failed on the new assertion.
  The self-check also found `internal/arbiterstop/heldround.go`'s way forward naming only the override and the place; it now names the `beam.autonomy` value too (separate commit).
- **F4** (`internal/stopclass/cells.go`, `internal/beamcli/autonomytable_test.go`): `ResolveCells` handles an unread place before an override, so an override equal to the narrowed verdict no longer shows `set in <source>`.
  `TestAutonomyView_CarriesTheResolvedCells` now expects the unread place and no source for `accept-held@full`, and checks the override-source rendering on a reading with no unread place.
  Red-check: with the old case order restored, that test failed on both new assertions.
- **F5** (`internal/boardengine/autonomypage.go`, `beammodes_test.go`): `renderAutonomyPage` says the root's level did not read, and that the table is the shipped one, when `RootCells.Read` is false.
  The self-check found no test for the notice; the row `AutonomyPageSaysTheRootsLevelDidNotRead` was added.
  Red-check: with the condition inverted, `TestRenderToDisk` failed on that row.
- **F6** (`pattern/PATTERN-autonomy-table.md`, `internal/dobbyengine/reportflush.go`, `tidy.go`): `unread column` is now `unread verdict`.
- **F7** (`internal/slackcli/doc.go`): the clause about the relay bounding the orch's creel posts is removed.

Gate: `lym gate test` over the changed packages passed (tier0, no failures) after the final change; `lym loom lint-comments` answered ok.

## Self-check

- fix-code-correctness, LOW: no test for the F5 notice — fixed (row added).
- fix-code-consistency, LOW: `arbiterstop/heldround.go` way forward omits the unread `beam.autonomy` value — fixed.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None reached me this round.
