---
round: 2
focus:
  - "Go distribution transfer, `(*hub).provision` and `writeGoRoot` in internal/farmlisten/provision.go with the spool, `unpackFiles` and `storeGo` in internal/farmserve: for a send that fails or is cut at any point, can a partial tree be kept under `<Go dir>/<version>`, and is a kept version without a regular `bin/go` replaced by the next send?"
  - "Provision lifecycle in internal/farmserve/connection.go (`beginProvision`, `requestLease`, `finishProvision`, `queueLease`): for leases that arrive before, during and after the Provision ends, including a failed one and a closed connection, is each answered once, in arrival order among equal priorities, with no race, leak or deadlock?"
  - "Provision gating and failure causes: does `(*hub).serve` in internal/farmlisten/accept.go provision only a farm it can run on, does `(*machine).provision` in internal/farmserve/provision.go report ready only when git and tmux meet lym's floor, and does `(*installer).run` report a cancelled context as a cancellation?"
  - "Tests of the farm's refusals in internal/farmserve (a symlink entry in the Go stream, `findGo` on a missing or non-release Go version, a lease waiting on a Provision that fails): does each test reach the branch it names, and would it fail if that branch were removed?"
---
