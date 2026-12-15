---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The matcher change is made as proposed, but the proposed test row (used 99, held) also passes without the fix, since a missing rate falls back to the key's 85. The row uses 86 and expects not held, which fails with the exact comparison."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1 (`4e0499940`): `orchWeekRate` counts a launch with `agentname.MatchesRole(launch.Kind, agentname.RoleOrch)`.
  New `TestHoldOrchReserve` row `ANumberedOrchStrandCountsAsAnOrch`: `orch-2` launches, used 86, 20h to reset, expects not held.
  Red-checked: with the exact comparison restored, the row failed (held by the key's 85).
- F3 (`4e0499940`, `d47d2be81`): the wall time starts at the earlier sample of the first counted pair; the doc comment, `docs/reference/claude-accounts.md` and the change description say so.
  New row `HoursBeforeTheFirstOrchPairDoNotDiluteTheRate`, as the review specifies.
  Red-checked: with `period[0].At` as the start, the row failed (limit 99, not held).
- F5 (`35bd5ca7e`): `ShowAccounts` renders the orch rate with `strconv.FormatFloat(rate, 'g', 2, 64)`.
- F2: `_lym/landing/summary.md` reads `**Door:** one-way`; `lym loom validate-description` passes.
  The line on the wall-time start was updated as well. `_lym` is not committed by this round.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: LOW, stale wall-time sentence in `docs/reference/claude-accounts.md` — fixed.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None. F4 is a `decision`-class finding held by the parent and is left out of this report.

## Rulings

None.
