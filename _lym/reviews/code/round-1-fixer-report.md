---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The Blast radius reads `runs`, not the proposed example `batten`: the diff can also break `lym loom start` and `step` in a hand-made pair and the `lym loom decision` verbs, which `batten` leaves out. The final-summary spec asks only for one word naming what breaks, and `lym loom validate-description` accepts it."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

## What changed

- F1: `shedrecipe.LoomRecordWriteEngine` is declared in `registry.go` and used by the registry key, `LoomRecordEngines`, `entries_recordwrite.go` and `loomcli/decision.go`.
  The local constant in `decision.go` is gone, and the package doc lists the new one.
- F2: the three errors of `refuseMissingStoredRecord` end in a way forward.
  The new subtest `UnreadableBoardRefusesNamingTheWayForward` reaches the board read failure.
  The fact the finding named as unverified: the hub reconcile logs a warning on an unparsable `board.json` and goes on, so the bootstrap's own read refuses.
  The test therefore reads the envelope from the last output line.
- F4: added the row for an unflagged jacquard entry with a stale record file.
- F5, F7: extended the doc comments of `bootstrapStageSeed` and `refuseMissingStoredRecord`.
- F6: set the Blast radius line in `_lym/landing/summary.md` (not committed, as the rules require), and added the new test case to its Tests section.
- F8: the `lym loom start` help names the stored-record refusal.
- F9: single-quoted the seed path in `noStoredRecordStartRefusal`, and in `disagreeingSeedRefusal` and the Record-Seed Stuck reason, with their tests.

- Gate repair for F1 and F5: rewrote the wrapped comment lines in `shedrecipe/doc.go` and on `bootstrapStageSeed` as one sentence per line.
  The default gate on `loomcli` and `shedrecipe` passed after it.

Verification: the default gate on `loomcli`, `loomshed`, `shedrecipe` and `battencli`, and the tier 1 run of `loomcli`, passed with no failures.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, package doc omits `LoomRecordWriteEngine`: fix as proposed.
- fix-consistency, LOW, start test doc and summary bullet omit the unreadable-board case: fix as proposed.
- fix-consistency, LOW, `disagreeingSeedRefusal` still unquoted: fix as proposed.
- fix-proposal, LOW, package doc omits the constant: duplicate of the first fix-consistency finding, fixed.
- fix-proposal, LOW, Blast radius `batten` names too little: fix as proposed (`runs`).
- fix-affected-set, LOW, Record-Seed Stuck reason still unquoted: fix as proposed.

## Disputed

## Deferred

## Rulings
