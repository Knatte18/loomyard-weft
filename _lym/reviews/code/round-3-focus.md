---
round: 3
focus:
  - "internal/battencli/catchup.go#catchUpRun: when a pass's own scoped catch-up succeeds and lists the run as Detached (a run detached by hand while the dobby owes no catch-up, owned here or elsewhere), does the run's parent get exactly one notice naming the detached HEAD, what waits and the way forward, and does the pass go on without a new refusal?"
  - "The once-per-detach record behind a detached run's notice, across internal/battencli/catchup.go, its wiring in internal/battencli/wire.go, any adopt path that tells a detach, and internal/dobbyengine/catchupwait.go#reportDetached: can the same detach be reported twice, can a later detach of the same run go unreported because the record is never cleared, and what happens when the post or the record write fails?"
  - "internal/dobbyengine's doc.go catch-up bullet and the doc comments on the detached-run reporting in internal/battencli and internal/dobbyengine: do they state which of the dobby, a pass and an adopt report a detached run, as the code does it?"
  - "_lym/landing/summary.md against the diff: does it name the function the detach read calls (fabricengine.ReadHeadDetached or another), cover the run owned elsewhere with a detached pair, the beam dobby's waiting hand-over and their tests, and does its Merge danger blast radius word cover the lym batten run pass catch-up and any agent instruction changes the diff makes?"
---

The open matter is the report of a detach met by a pass's own catch-up.
