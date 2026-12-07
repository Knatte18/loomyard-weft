```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F1 and F2 as the fixer carried them out.

no findings

What I tried against F1:
- **Moves without a history entry:** this would leave a stale arrival Stuck to be named. Goto and relaunch both append an `OutcomeGoto` entry when they move the run, and the step loop's routes record the entry that caused each move. A relaunch already in effect moves nothing.
- **The row's own halt, awaiting and reroute-cap entries:** they are skipped, so the arrival is still found.
- **The row's own Done from the hard-failure arm:** it stops the scan. It also ends the bounce episode, so the next Stuck bounces rather than halting and no clause is lost.
- **A self-routing `OnStuck`:** the entry has `RoutedTo` set, so it is read as the arrival.

For F2, the added spec lines match what the code persists.

Calls made:
1. `grep` for writers of `CurrentProducer` and `History`: my context did not show whether anything outside the step loop moves the run.
2. Read `internal/shedengine/goto.go` lines 135-314: my context did not show whether the relaunch move always appends its goto entry.

No throwaway repositories created.
