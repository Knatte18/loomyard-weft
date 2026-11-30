---
round: 3
focus:
  - "internal/loomshed/dependencyawait.go (`showOverCap`, `realign`, `route`, `reAlignPlan`): can a crash, cancel or failed commit anywhere between writing the over-cap reason (`realign_over_cap` on the plan-ahead record) and shed persisting the row's Stuck (internal/shedengine/run.go, after `Call` returns) let a re-called row end Done, or Stuck on text that does not name the report, before the parent has had a Stuck naming it?"
  - "Where the over-cap path decides that a Stuck was already persisted (the row's seam, its wiring in internal/loomcli/aheadwiring.go, and any fill in internal/testkit/envkit/envkit.go and internal/battencli): does the evidence it reads match what shed writes, including how history entries are folded (internal/shedengine), their timestamps, which run's status file is read, and what happens when the read fails; and do the tests drive both outcomes?"
---

Both entries concern the over-cap Stuck's survival across re-entry.
