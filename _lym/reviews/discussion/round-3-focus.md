---
round: 3
focus:
  - "D4 in _lym/discussion/decision-record.md, the root-package bullet about the single fake engine (around lines 96-99): can the rig as decided express each capability both present and absent? Check what the plain fakeEngine implements (fakes_test.go:450, :460, :462, :504, :511) against the branches that need a capability missing (wait.go:2067, interruptguard.go:34-36, startupsetup.go:57), how tests reach them today (wait_test.go:1326, hold_test.go:61, session_test.go:604 and :614), and whether the D4 Review bullet (around line 241) still agrees."
  - "D7 in _lym/discussion/decision-record.md (around lines 180-182), its Review bullet (around lines 251-252) and the plan-writer note (around line 259): do the before and after tier1 measurements read the run's own whole-package cost on comparable test sets? Settle which host runs each call, what a failed package leaves in package_costs' latest entry (ratchet.go:223-226, report.go:328-333), what evidence shows the tier ran over the four packages (report.go:339-358, :419-441), and whether a farm run's locally rerun host-skipped tests reach the record's PackageCosts (farmroute.go:790-845)."
---
Both entries cover text that changes in response to this round's findings.
