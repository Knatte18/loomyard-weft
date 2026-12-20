---
round: 1
entries:
  - key: halted-leader-loses-queue-place
    status: closed
    finding: F1
    reason: "cf63de2b9 and 10aaaa6f7: both HaltNoFailingRun sites go through haltNoFailingRun, which holds the entry; Prune spares a held entry while its pair stands, and Join keeps the first JoinedAt and writes Held false"
  - key: lone-gate-no-failing-run-loses-place
    status: closed
    finding: F2
    reason: "cf63de2b9, 10aaaa6f7 and fca067ee7: gateAndFix, which the pre-verify also runs, calls gateStop, which halts HaltNoFailingRun with the entry held before any outcome or fixer attempt; the summary sentence is gone"
  - key: finalize-gate-still-falls-back-to-local-host
    status: closed
    finding: F3
    reason: "e987b2722 and 10aaaa6f7: finalizeOnFarm pins a --gate finalize call to the farm and bars the fallback, rerun and budget re-run; local runs remain for bars, no farm or peer, unsendable runs and skipped tests; the summary decision is gone"
---
