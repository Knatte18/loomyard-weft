---
round: 1
focus:
  - "internal/beamcli/dobbywatch.go and internal/dobbyengine/passes.go: does a tick that reads again only the named runs keep a stale view of any run whose state can change without a watch event, such as a ref or remote change, a removed run, a new run or a paused run?"
  - "internal/dobbyengine/loop.go: does every full-read condition the goal and commit message name (probe tick, run owed a full pass, board.json, pause records or runs directory change, tick after a failed or held listing) force a full read, and is a pass-exit wake counted as the goal asks?"
  - "internal/battencli/dobbyreads.go and internal/pairteardown/runread.go: does the single board read, owner read and machine-name read per listing give the same statuses, owners and parents as the per-run reads it replaces, including on a read error?"
  - "Goal asks for one repository handle per tick: does the diff reuse the go-git handle, or is the per-read gitrepo.New cost left unaddressed?"
  - "Goal asks to profile first: does any commit or doc carry before and after figures for claims of improvement?"
  - "Tests: do the new dobbywatch, passes and runread tests assert independent expected values, and does the farmrun_integration_linux_test.go change loosen any check that exists at the review base?"
---

Seed focus from the decision record's Goal and the diff stat; no round has been judged.
