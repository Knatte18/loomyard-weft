**Blocked: the gate did not run tier1, and I changed no code.**

The reported failure is left unfixed:

- `gate test`: "the call's host is farm, and no listed peer can take tier1: the peer septim: no farm is connected to the farm listener".

This is the state of the peer farm, not a fault in the code, so no source change clears it.
I ran `lym gate test --gate darn-write` again twice and neither run got past waiting for the farm.
`lym gate status` shows the listener live with `farms: []`, although each call starts the farm's server over SSH.

The report and the log tail show no `go vet` or test failure, but no tier1 test has run, so the change is untested by this gate.

Way forward, for the parent or operator: on septim, check why the farm server does not dial in.
`lym gate status` names `lym gate farm start`, the start's log on the farm machine and `lym farm --probe`.
Run the gate again once `lym gate status` lists a connected farm.
