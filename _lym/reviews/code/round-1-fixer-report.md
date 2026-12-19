---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- **F1**, commit `fab00e679`, `internal/machinecli/sweep_integration_test.go`:
  `sweepFixture` holds the second clone, and the rename step pushes `o-old` from it after the refusal's pull.
  - Premise read: `checkHub` pulls before it reads the owners (`internal/machinecli/set.go`), and `pullBoard` is a real Bolt pull.
  - The fix's two unverified facts hold. The second clone's push succeeds at that point, since the flow passes.
  - Red check of `TestName_SweepsHubs` at tier 1: with the rename's pulls removed
    (`checkHub`, the owner write and the registration write, each only for the name `osl46`),
    `RenameSweepsEveryHub` ran and failed with `hub a owner of o-old = ""; want "osl46"`, and on origin's empty registry.
    The breaks are restored, and `git status` showed a clean tree afterwards.
  - Removing the `checkHub` pull alone was not tried: the owner and registration writes pull first on their own.
- **F2**, `_lym/landing/summary.md`: replaced the "writes nothing" sentence with the proposed text.
  Not committed, as the file is a run record. `lym loom validate-description` passes.

## Self-check

The three lenses reported the same finding, merged here. All three returned a report.

- fix-code-correctness, fix-code-consistency, fix-proposal; LOW; fixed:
  the after-cost in the change description predated the F1 change.
  A whole-package tier 1 run on the fixed tree reported 452 processes and 452 git calls, and the table now says so (was 445).

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
