The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/full-arbiter-rulings/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/arbiterstop.TestRuleBudget/spent_continue_with_an_undeferred_blocking_closes_both:
internal/arbiterstop/budget_test.go:62: RuleBudget(halts, {Round:0 Cause: Decision: Unreadable: LiveRed:false AwaitsOperator:false OpenBlocking:[F1] Deferred:[] ContinueSpent:true GrantRound:0 ReviewPath: LedgerPath: FixerReportPath:}).MayContinue = true; want false
internal/arbiterstop/budget_test.go:65: RuleBudget(halts, {Round:0 Cause: Decision: Unreadable: LiveRed:false AwaitsOperator:false OpenBlocking:[F1] Deferred:[] ContinueSpent:true GrantRound:0 ReviewPath: LedgerPath: FixerReportPath:}) gave 1 Closed reasons ["the accept is closed: BLOCKING findi...

github.com/Knatte18/loomyard/internal/arbiterstop.TestRuleBudget/spent_continue_closes_only_the_continue_at_halts:
internal/arbiterstop/budget_test.go:62: RuleBudget(halts, {Round:0 Cause: Decision: Unreadable: LiveRed:false AwaitsOperator:false OpenBlocking:[F1] Deferred:[{ID: Summary: Reason:}] ContinueSpent:true GrantRound:0 ReviewPath: LedgerPath: FixerReportPath:}).MayContinue = true; want false
internal/arbiterstop/budget_test.go:65: RuleBudget(halts, {Round:0 Cause: Decision: Unreadable: LiveRed:false AwaitsOperator:false OpenBlocking:[F1] Deferred:[{ID: Summary: Reason:}] ContinueSpent:true GrantRound:0 ReviewPath: LedgerPath: FixerReportPath:}) gave 0 Closed reasons []; want 1

github.com/Knatte18/loomyard/internal/loomcli.TestLoomArbiterSeam_AwaitsOperator/a_marked_round_with_no_decision:
internal/loomcli/drivewiring_test.go:171: AwaitsOperator() = (false, <nil>); want (true, nil)

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
