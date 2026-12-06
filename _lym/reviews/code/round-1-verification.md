---
round: 1
entries:
  - key: start-stamp-check-cannot-fail
    status: closed
    finding: F1
    reason: "Commit c395508e6 moves os.Remove(hubStampPath(loc)) with a t.Fatalf into requireStartRefusal before the start call, so both the go-driver and llm-driver starts must rewrite the stamp that the closing stamp check reads; _lym/landing/summary.md now says keeping every assertion able to fail."
---
