# batten: wait for a late inner driver instead of failing Run-Shed

Batten's Run-Shed could fail with "driver did not take its driver lock" while the inner run went on.
`lym loom start` gave up waiting on a spawned Go driver that was still alive, and batten read that refusal as a failed spawn.
The row then stayed `failed` while the late driver took the lock and drove the run.

With this change:

- `lym loom start` refuses that case with the new retryable kind `driver_starting` and leaves the driver running.
  The message says the driver is alive without its lock, and names `lym loom status` and the driver log as the way forward.
- Batten maps the kind to `battenshed.ErrChildDriverStarting`, and the Inner-Run row yields instead of failing.
  A later pass adopts the driver once it holds the lock.

## Design decisions

- The handshake's wait is not lengthened.
  A driver that is still alive when it ends is reported as such, however long it then takes.
- A `driver_starting` spawn writes no spawn confirmation, so a later pass looks for the driver again.
- A respawn refused this way counts toward the respawn cap, like a successful one.
- A later pass that finds the driver still without its lock spawns again, which can start a second `lym loom drive` process.
  Whichever process loses the driver lock exits, so at most one drives the run, and the respawn cap bounds how many are started.
  The docs that claimed the bootstrap is idempotent against any live driver now say this.

## To check by hand

- No run with a real slow-starting Go driver was made to watch Run-Shed yield and then adopt it.
- Respawn safety wording, in the `Call` doc comment in `internal/battenshed/innerrun.go`:
  check that it no longer claims a respawn never stacks a second driver, and that its account of the lockless Go driver holds.
- Coverage of the `driver_starting` kind: `TestDispositionForHandshake` pins the kind `driverStartingRefusal` returns.
  No added test drives the deadline path in `internal/loomcli/start.go`, so check that it emits that helper's fields.

## Merge danger

**Door:** two-way
**Blast radius:** loom-batten
