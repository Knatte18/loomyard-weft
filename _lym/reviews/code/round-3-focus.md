---
round: 3
focus:
  - "internal/landingshed/finalize_gather.go#timeToFinalize: in Finalize.Call (internal/landingshed/finalize.go), mergeUnlocked (owner checks, lock-free merge, any conflict session) runs before joinQueue, so a sibling can sit in its Finalize row with no queue entry. Is such a sibling waited for, does one whose time in that row exceeds the row's median plus the window stop being waited for, can the estimate go negative, and is a run past Finalize left out?"
  - "internal/landingshed/finalize_gather_test.go#TestTimeToFinalize and the TestGatherBatch rows: does a test fail if a run at Finalize with no queue entry is ignored, or if an overdue one at Finalize is still waited for?"
  - "_lym/landing/summary.md, timeToFinalize's doc comment, PATTERN-landing.md, pattern/ background files, template.yaml and the landingshed role file and recipe comments: does each statement about which sibling runs the batch wait covers match the code, including a Finalize-row sibling that lands through GitHub and never joins the queue?"
---

The entries cover the one matter still open and the texts that describe it.
