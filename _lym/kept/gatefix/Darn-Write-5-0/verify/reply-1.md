## Fixed

Nothing.
The report lists no code failure, and I changed and committed nothing.

## Left

`gate test --gate darn-write` ran no test: tier1 runs on the farm, and no farm was connected.
The error reads: "the peer septim: no farm is connected to the farm listener".
I re-ran `lym gate test --gate darn-write` and got the same error.
`lym gate status` then showed the farm listener live with no farm connected (`farms: []`).

No source edit fixes this, so the change under `ae95df219` is untested by this gate.
The farm has to connect first: by `lym gate farm start`, or a gate call while the farm machine answers over SSH.
When the start fails, `lym farm --probe` on the farm machine lists the causes.
