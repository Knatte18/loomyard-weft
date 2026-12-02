---
round: 1
ledger:
  - key: merged-copies-drop-guard-kills
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: guardkill-shape-change-no-protocol-bump
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-door-two-way-wrong
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: farm-no-verdict-record-drops-guard-kills
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings, all with fixes the review text spells out.
`mergeCopies` in `internal/gatecli/copies.go` folds no `GuardKills`, so only the first copy's kills reach the record.
`farmwire.GuardKill` changes shape while `ProtocolVersion` stays at 4, against `internal/farmwire/doc.go`.
The change description calls the door two-way across a record and wire format other binaries read.
`runFarmAttempt` in `internal/gatecli/farmattempt.go` drops `result.GuardKills` on the low-free-space no-verdict path.
