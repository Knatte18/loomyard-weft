```yaml
lens: fix-way-forward
outcome: reported
```

fix-way-forward lens: checked that each way forward the fix added can be reached from the state it names and makes progress.

**Finding 1: MEDIUM.**
- **Changed text:** D4, "the loom review loop's cap, which is the Bouncer's `atHardCap`, read by its soft-cap window, its awaits-operator mark and its way-forward text". With this change, the escalation's awaits-operator mark is listed among the readers that read the grant.
- **Summary:** The mark cannot see the grant at the granted stop. That stop reaches the driver still marked as the operator's alone, so the arbiter path D4 adds is reached only if the record says the driver's fact overrides the stored mark.
- **Evidence:**
  - The Bouncer computes the mark once, when it writes the escalation record: `recorded.awaitsOperator = b.awaitsOperator(round, recorded)` (internal/shedadapters/bouncer.go:1747-1749). A re-call reads it back from the record and never recomputes it (bouncer.go:1732-1737).
  - D4 has the driver record the grant only after it sees that stop. So at the old cap the mark is written as `awaits_operator: true`, since bouncer.go:1779-1793 finds an open BLOCKING finding at the cap at `full`.
  - The driver's awaits-operator fact is that stored mark: `return found && facts.Decision == "" && facts.AwaitsOperator` (internal/loomcli/drivewiring.go:172), used at internal/sheddriver/drive.go:1068-1073 and driverules.go:300.
  - The record's way-forward text was also rendered at the old cap with the operator's wording (bouncer.go:1750-1754, 1905-1907).
  - Fix: say that the driver's awaits-operator fact and the arbiter read the grant over the recorded mark. Do not list the mark among the readers that read the grant.

Every other way forward the fix added checks out:
- D3's below-cap `accept` for a ruling that leaves no fixer work: bouncer.go:1958 offers accept below the cap at any cause.
- The new hand-on bullet over an open BLOCKING finding or a red gate.
- The in-scope check widened to any cause when a grant exists.
- The flush that every dobby now holds.
- The new D1 acceptance row for a run at `full` under a dobby at `halts`.

Tool calls:
1. grep of circling.go and escalation*.go for the awaits-operator mark: my context lacked where the mark is stored and read.
2. grep for `.AwaitsOperator` consumers across internal and cmd: my context lacked whether the driver's fact reads the stored mark.

I created no throwaway repositories.
