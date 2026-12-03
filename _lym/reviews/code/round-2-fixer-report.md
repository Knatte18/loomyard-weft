---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: The review's preferred change, keeping a key whose value differs from the fork point, rests on a read it left unverified, and no such read was established. The review's other choice was made, accepting the window and stating it. The proposed text named pipeline rows, which the repository files may not, so the sentence says "the setup before the first mark" instead.
---

## Changes

- F1, `internal/loomcli/pawlwiring.go` `dropForkedAccounts` comment: says a value set in the unmarked pair is dropped as well, and only while the setup before the first mark is halted. Commit `loomcli: fix F1`.
- F1, `docs/reference/claude-accounts.md`: adds that a key set in the beam before its first mark is dropped too. Same commit.
- F1, `_lym/landing/summary.md`: the third Design-decisions bullet no longer reasons from "no one can set a value before the pair exists". `lym loom validate-description` answered `ok: true`. The file sits under `_lym`, so it is not in a commit.
- F1, `internal/landingshed/finalize.go` `configChangeNotice` comment: now reads "drops the values its file holds before its first mark" and "a value set after that mark is its own", from the affected-set fork's LOW. Separate commit `landingshed: fix F1`.
- No test changed, so no red-check applied.
- `go vet` passes on `./internal/loomcli` and `./internal/landingshed`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: LOW, `finalize.go` comment left saying "set in the beam later"; fixed as proposed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
