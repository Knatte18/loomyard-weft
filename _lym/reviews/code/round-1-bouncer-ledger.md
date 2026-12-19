---
round: 1
ledger:
  - key: driver-beat-tracks-waiter-not-strand
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: beat-comments-overstate-liveness
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: future-dated-beat-reads-live
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 opened three keys.

- `driver-beat-tracks-waiter-not-strand` (F1): the beat is written only inside the `--until-stop` waiter. A live driver handling a stop therefore reads as dead after DriverBeatStale, and a late strand that dies before running a waiter is never revived. The parent must either rule that the waiter-scoped beat is acceptable or name a driver-wide record.
- `beat-comments-overstate-liveness` (F2): changed comments claim the beat stays live between an llm driver's steps and that the waiter runs in the driver's session. The wording depends on how F1 is settled.
- `future-dated-beat-reads-live` (F3): DriverBeatLive has no lower bound on the beat's age.
