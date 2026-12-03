---
round: 1
focus:
  - "internal/battencli/inflight.go `arbiterInFlightFrom`: does a strandless marker reading alive until its deadline hold for the right cases only, and can a stale marker (a crashed start that never removed it) hold the notice past a sensible bound? Check that the deadline is honored by the notice hold's caller, not only reported."
  - "internal/battencli/inflight.go `readTacklerAsArbiterMarker` shares `arbiterInFlightFrom`: does the strandless-alive rule change what a tackler marker without a strand guid now does, and is that licensed by the board entry, which names the arbiter only?"
  - "internal/shedarbiter/call.go `writeMarker` and `removeMarker`: does every former `WriteArbiterMarker` and `RemoveArbiterMarker` call site in the package go through them, are error paths and returned values unchanged, and is the log written only after a successful write or removal?"
  - "internal/sheddriver/agentshuttle.go `RunnerShuttle.Start`: is the new logging in scope of issue #377's suggested fix, and does it call `run.StrandGUID()` safely on every non-error return?"
  - "internal/battencli/wire.go to inflight.go move: is the ratchet value in cmd/lym/filelength_test.go lowered to match the file as it now stands, and are no references or doc comments left dangling?"
  - "The Root-Cause trailer on 7f82aff36: does it name the defect the diff removes in `arbiterInFlightFrom`?"
  - "Test economy: `StrandlessMarkerReadsAlive` is a table row in `TestArbiterInFlightFrom`; check whether the new logging has any test where a break would lose data or corrupt state, or only a needless one."
---

The board entry asks for the strandless-alive rule in the batten notice hold; the logging comes from the imported issue #377 section of the same entry.
