# Operator step for session-prices-and-spans, asked in question #10801

`step-session-prices-and-dcfed26c` · Note · user · done

Agent `ly:session-prices-and-spans:darn` of run `session-prices-and-spans` asked, in its question #10801, for a step only the operator can take.

The step: `lym farm --probe (on the farm machine; fix what it lists), or connect the farm with: lym gate farm start (for a peer that serves as its own user: lym machine start). Then reply to ly:session-prices-and-spans:darn that a farm is connected, so it can run the gate again.`

The question waits on the orch, which answers it once the step is taken.
lym closes this note once the run has moved on; close it sooner with `lym board set-status '{"slug":"step-session-prices-and-dcfed26c","status":"done"}'`.
