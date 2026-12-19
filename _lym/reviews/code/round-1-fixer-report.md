---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The fix asked for the whole already-approved reading to be written as unobserved; Neve's half was observed, since the writer session's lym peer list showed septim as approved here before the operator's run, so only Septim's half is written as not captured. Its pool_slots 1 against 8 comparison was dropped after the self-check, since both approve paths default to 1 slot and the 8 slots belonged to the farm link, not to a peer record."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## Changes

Commits `2e51be370` (all findings) and `5690e3789` (self-check corrections to F1).

- `docs/research/peer-machines-live-trial.md`
  - F1 (fixed differently): three faults instead of four, with the missing pairing-code prompt gone.
    Step 2 says neither first approve printed `pairing_code` and gives the re-approve reading.
    The preamble outcome no longer names a missing prompt.
  - F2: step 1 lists each asked item as recorded, not run or not captured.
  - F3, F6: step 2 records the join, the offer and Septim's peer record as far as captured, and moves the offer's missing host there.
  - F4, F5: the drop-in is claimed for Septim alone, and the forced commands and `permitlisten` restrictions are stated as not exercised.
  - F7: only the interop check is called WSL-only; the swap check's way forward is.
  - F8: step 3 says the repeat crossed the cap and why.
  - F9, F10: the tailnet address is a placeholder, and the step 4 sentence is reworded.
- `docs/research/README.md`: the index outcome matches the preamble (F1, F7).
- `_lym/landing/summary.md` (not committed): its result bullets match the report (F1, F7); `lym loom validate-description` passes.

No test was added or changed.
`lym gate test --guards` passed before each commit, and `lym loom lint-comments` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM (fault heading and description bullet claim every hub-less approve is silent): fixed as proposed.
- fix-code-consistency, LOW (outcome states a re-approve that fault 1 does not): fixed as proposed.
- fix-proposal, MEDIUM (`pool_slots 1` against 8 slots supports nothing): fixed as proposed, the sentence is deleted.
- fix-proposal, MEDIUM (same heading overclaim as the first consistency finding): merged with it, fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
