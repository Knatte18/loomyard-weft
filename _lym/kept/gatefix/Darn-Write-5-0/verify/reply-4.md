# Gate fixer reply

Fixed: nothing.
No file is changed and no commit is made.

## Left

- **Guard gate (`darn-guards`), tier0 not run.**
  The call's host is `farm`, and no farm is connected to the farm listener (peer `septim`).
  This is not a fault in the source.
  Two re-runs, about three minutes apart, ended with the same refusal.
  `lym gate status` shows the listener live and `farms: []`.
- **Row gate (`darn-write`), tier1 not run.**
  One run ended with the same refusal, so the diff's packages are untested.

## Way forward

Connect the farm, then run the gate again.
`lym gate status` says it connects once `lym gate farm start`, or a gate call made while the farm machine answers over SSH, starts its server.
The gate calls here reported starting it over SSH, and no farm dialled back.
When the start's log on the farm machine names a failed start probe, `lym farm --probe` on that machine lists the causes.
I did not check the farm machine.
