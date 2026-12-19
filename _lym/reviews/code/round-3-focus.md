---
round: 3
focus:
  - "internal/battencli/inprocess.go#RunPassInProcess: does a tier0 test drive the panicked-pass path, namely a panic in a goroutine the pass starts with gopanic.Go while the pass body is still blocked, returning dobbyengine.PassExitPanicked with an error envelope naming the panic, plus a panic on the body's own goroutine and a clean return of 0? Would the test fail if the catcher were not on the pass's context or the select ignored the panic?"
  - "internal/battencli/inprocess.go#RunPassInProcess: if a seam was added so a test can inject the pass body, does the exported function behave as before for real callers, including the newBattenCLI command run through clihelp.RunRootCtx and the c.inProcess wiring (registerSeededRun, stopOnCancel)?"
---

The panicked-pass path is part of the bug fix and was ruled in scope, but no test drove it.
