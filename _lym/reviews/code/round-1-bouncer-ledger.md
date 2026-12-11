---
round: 1
ledger:
  - key: dobby-owed-since-ignores-older-landings
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-call-understates-retired-clear-record
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: pushledger-dir-doc-names-clear-time
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three consistency findings and none of design class.

- F1: `owedSince` in `internal/dobbyengine/pushsummary.go` prefers `FirstOwed` over older standing landings, so it can report a later time than the sync field counts from.
- F2: the `## Merge danger` section of `_lym/landing/summary.md` calls the door two-way and names too small a blast radius, although `clear.json` is no longer written.
- F3: the `PushLedgerDirName` doc in `internal/lymdirs/dirs.go` still names the clear time.

Each finding states the result of its fix.
