---
round: 1
entries:
  - key: orch-settle-time-runs-to-next-step-end
    status: closed
    finding: F1
    reason: "f7500666e: settleTimeOf in internal/reportengine/orchsettles.go now ends at movedOnAt, the next entry's StartedAt or else its At and never LastAt; the weeks_test.go row sets StartedAt before At and asserts the 465s median, which matches the StartedAt values by hand."
  - key: every-settle-and-triage-event-important
    status: closed
    finding: F2
    reason: "a9691b29d: importantKinds in internal/hubevents/importance.go keeps only KindSeverePost, KindLanding and KindRunStart, so settles and triages fall to the deciding-actor rule; TestImportant has go-rule and ly:DOBBY triage routine rows and a tackler settle important row, and the doc.go and digest.go texts follow."
---
