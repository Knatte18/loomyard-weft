---
round: 3
focus:
  - "internal/gatecli/budget.go#rerunOnOwnSlots: settle whether the farm route's budget re-run takes this machine's tier slots through acquireSlot (internal/gatecli/run.go), so the gateslot wait record and the slots phase are written and removed as in rerunAfterFarm (internal/gatecli/farmroute.go), and whether a running phase is reported before the re-run."
  - "git log over the review range: settle whether a commit that makes the farm re-run take its slots outside the farm lease carries a Pattern-Departure trailer naming PATTERN-gate-slot with a reason that entry's text forbids."
  - "internal/gatecli/farmroute_integration_linux_test.go#TestRunFarmFallsBackAndRerunsLocally: settle whether a test drives checkBudget on the farm route, after a farm verdict that stands (farmroute.go runFarm) or in rerunAfterFarm, and asserts the run record's budget findings and the slot and phase behavior."
---
Focus covers the open design finding and its test under the parent's ruling on the farm route's budget re-run.
