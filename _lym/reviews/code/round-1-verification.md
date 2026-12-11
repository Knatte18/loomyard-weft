---
round: 1
entries:
  - key: failed-stop-write-not-hard-stop-for-drivers
    status: closed
    finding: F1
    reason: "b09fba259 sets unrecorded in runLoop's WriteFailedStop err branch and, after interruptedRecord has written the on-disk record, sets res.full kind and transient to empty so shortStepErrFields copies an empty kind into the envelope (loop.go:333); loopExitStop sets step kind empty before output.ErrFields (loopwait.go:748); driverules.go:291 hands back !OK && Kind==\"\"; both subtests assert env kind empty; doc.go 45/114, comments and driver stencil (0974eba18) name the empty kind"
---
