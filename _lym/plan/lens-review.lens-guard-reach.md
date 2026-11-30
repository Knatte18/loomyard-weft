```yaml
lens: guard-reach
outcome: reported
```

Guard-reach review: can each guard, refusal and test row the plan's cards add be reached through a real entry point?

**BLOCKING: Card 16, `pickListenAddress`, which replaces a held port, fires against the hub's own listener.**
- `runFarmPair` picks the address before `startFarmListener` checks for a live listener.
- After a first pair, the hub's own `lym gate farm listen` holds `0.0.0.0:<port>`. A second pair therefore finds the written port held, picks a new port, writes it, ends the live listener through `runproc.EndRole` and prints a new command.
- D6's held-port branch is meant for a port another program holds, but the hub's own listener reaches it on every re-pair.
- `TestFarmPair`'s last row ("a second pair keeps the token and the address") then fails.
- Evidence: card 16's Intent (pick first, then "startFarmListener … unless farmlisten.ReadState shows a live listener on the address") and its `TestFarmPair` rows.

**BLOCKING: Card 15, `TestFarmListenAuthenticatesTheFarm`'s held-port row cannot reach the bind-failure cause.**
- In card 13, `farmlisten.Run` takes the listener lock before it binds, and a held lock returns `ErrRunning`.
- A second `lym gate farm listen` in the same hub shares `farmPaths`, so it stops at the lock. It never binds and writes no cause.
- The row ("a second listener started on the held port exits, its status cause naming `lym gate farm pair`") therefore never sees that cause.
- To reach the cause through the real verb, a foreign process must hold the port while no listener of the hub runs.
- Evidence: card 13's Intent ("Run takes the listener lock … a held lock returns ErrRunning … then … binds") and card 15's Tests.

**MEDIUM: Card 11, the `ErrRunning` refusal names a holder pid that nothing writes.**
- The card says the pid comes from the lock file ("which the lock file records").
- `internal/lock` only acquires and releases locks (`AcquireWriteLock`, `TryAcquireWriteLock`, `AcquireWriteLockWithin`, `Release` in `internal/lock/lock.go`). It writes no pid.
- `TestRun`'s row "naming the holder's pid" therefore has no pid to read unless the card prescribes `farmserve` writing one. It prescribes no such write.
- Evidence: `internal/lock/lock.go:31-110` and card 11's Intent.

**MEDIUM: Card 9, `Receive`'s refusal of a header announcing more than `MaxFrameBytes` is reached by no row.**
- `Send` refuses an oversized body first, so a peer using `farmwire` can never produce such a header.
- The only `TestConn` row covers `Send`'s refusal.
- Reaching the `Receive` guard takes a raw write of a header to the underlying `net.Conn`, and no row plans one.
- Evidence: card 9's Intent ("Receive refuses a header announcing more and closes") and its `TestConn` rows.

**MEDIUM: Card 9, the wrong-token rows of `TestHandshake` assert a state the handshake cannot produce.**
- Both ends write their proof before verifying the peer's ("writes its Proof, reads the peer's proof and checks it").
- With mismatched tokens, both checks fail, so both ends return `ErrProof`.
- Neither end is left reading end of stream as "the other end", so the row's split expectation cannot occur.
- Evidence: card 9's Intent and its `TestHandshake` rows.

**LOW: Card 9, write-then-read handshake rows over `net.Pipe` deadlock unless each write runs concurrently with the peer's read.**
- `net.Pipe` is synchronous and unbuffered.
- Both ends opening with a write of their challenge block each other.
- The rows reach their guards only if `Handshake` writes concurrently, which the card does not state.
- Evidence: card 9's Intent and Tests ("all tier0 over `net.Pipe`").

**LOW: Card 13, the guard "a second connection from a farm machine already held replaces the first" is reachable but no row drives it.**
- It is reached only when a server redials within the 15 s before the listener notices the lost connection.
- Neither `TestRun` nor the tier1 tests plan that sequence.
- Evidence: card 13's Intent and its Tests.

Tool calls:
- One grep of the non-test files in `internal/lock` for a pid. My context had no record of whether the lock files hold a pid, which card 11's claim rests on.
