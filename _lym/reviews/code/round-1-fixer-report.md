---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1** (commit `d8b23e832`): `contracts/orchrole/role-intake.md` now says that setting `board.intake_trusted_logins` is the `vet-issue` row's step in `lym beam autonomy`.
  `lym gate test --guards ./contracts/orchrole` ran with no failure reported.
- **F2**: the Tests section of `_lym/landing/summary.md` now gives `internal/boardcli`'s counts and CPU time and claims no saving.
  `lym loom validate-description` passes.
  The unverified fact is settled: `lym gate report` holds a figure measured by this branch's run that started 2026-12-17T16:03:39.
  It holds no tier1 baseline of the package, so the baseline given is tier2's, which tier1 is judged against:
  340 processes, 338 git, 2.33 s CPU on `neve`.
  The newest tier1 figure is 340 processes, 338 git, 3.04 s CPU.
  Empty commit `800273fb1` corrects the saving claimed in the message of `2d12d7bd4`, which is not amended.

No test was added or changed, so no red-check applies.

Observed outside this round's findings and left unchanged: the self-check reports that the header comment of `internal/boardcli/cli_test.go` says every `runCLI` call spawns `git rev-parse`, which the current root resolution does not do.
I did not verify it.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW (commit `2d12d7bd4`'s message still claims a saving): fixed with the correcting commit `800273fb1`.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
