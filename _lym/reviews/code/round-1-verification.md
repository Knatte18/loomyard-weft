---
round: 1
entries:
  - key: recur-settable-by-any-session
    status: closed
    finding: F1
    reason: "860d621d1 and ba68af938 add checkRecurChanges (boardengine/recur.go), called beside checkParkChanges in board.go, refusing a non-operator, non-orch set of recur or change to a recurring note, and judgeIntakeAdd refuses recur"
  - key: recurring-filing-no-settlement-row
    status: closed
    finding: F2
    reason: "860d621d1 adds the file-recurring row (lym at every level) and lists it in stopclass/actions.go, and daemon.fileRecurring files only on stopclass.Decide's lym verdict at the prime's level, wired in beamcli/dobbydeps.go"
---
