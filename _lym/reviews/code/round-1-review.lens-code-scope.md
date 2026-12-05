```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record.

**Decisions** (the decision record alone is the answer key, and it has no `Added after Discussion` entries):
- G1: make `internal/gateslot TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld` hold on its first run under load.
- G2: make `internal/kwinplace TestAcquireWithin` hold on its first run under load.

**Per change:**
- **C1. Probes take a shared lock instead of an exclusive one** (`internal/gateslot/priority.go:216`, `internal/gateslot/pool.go:482-485`, plus the matching doc lines in `internal/gateslot/doc.go:32-33`, `priority.go:185-186` and `pool.go:482-483`). Traces to G1. Two probes running at once read each other as a held crashed ticket, which produced the extra waiter the test failed on.
  - The `lockIsHeld` part covers the slot and drain-lock probes, which this test does not exercise directly. It is the same probe defect, and `heldTicketCounts` (`priority_test.go:63`) probes tickets through `lockIsHeld`, so it traces to G1 as the same root cause rather than unrequested scope.
- **C2. `heldTickets` removes a ticket file its own lock recreated** (`priority.go:209-215`, `224-228` and the doc line at `189`). Traces to G1. The test's final assertion on the queue files (`priority_test.go:188-198`) failed on the leftover recreated ticket.
- **C3. `TestWaiters` holds a shared lock on the crashed ticket for the whole test** (`priority_test.go:17`, `139-144`). Forced by C1: it is the regression assertion for the probe fix.
- **C4. `TestAcquireWithin` counts the given-up acquire call only after that call returns** (`internal/kwinplace/runner_test.go:595-606`, `622-625`). Traces to G2.

**Per decision:**
- G1 is built by C1 and C2, with C3 forced by C1.
- G2 is built by C4.

**Findings:** none. Every change traces to a goal point or is forced by one, and both goal points are built. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

I created no throwaway repository.

Tool calls: none.
