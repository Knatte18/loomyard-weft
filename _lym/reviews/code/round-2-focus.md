---
round: 2
focus:
  - "In `ender.end` (internal/runproc/end.go) and `planRecords`: does every step loop that an end sequence signals get an end notice before the first signal, under the owner and the pid and start time that `ReadOwnEndNotice` reads? Consider a loop below another owner's record (a batten loop below a dobby, spawned through internal/beamcli/dobbydeps.go and internal/battencli/drive.go), a loop not yet registered by `OnStart`, and whether any notice written this way is ever left unpruned."
  - "In internal/sheddriver (`parseDriveStop`, `decideDrive` in driverules.go), the way-forward text of `interruptedError` in internal/shedverbs/loopenvelope.go and contracts/stencils/shed/shed-template-driver.md: can any driver, live or following the printed advice, re-step a run whose stop lym made on purpose? Include a stop built from a status file that has no loop object."
  - "In internal/shedverbs/loopwait.go, take each way a loop can be reported dead (`deadLoopStop` with its teardown branch, `loopExitedEarlyStop`, the busy retry): does each give a cause and `deliberate_stop` that agree with the marks in the loop log and with the comment of `DeliberateStopCause` and internal/shedverbs/doc.go?"
  - "Does a test join a real end sequence to the deliberate halt, so that a notice written under a wrong owner or key fails it? Look at internal/shedverbs/loop_unix_integration_test.go, loop_integration_test.go and internal/runproc/end_test.go, and check that the changed rows assert what their names say."
  - "Do the consumers and texts of a deliberate stop agree with each other: `noteStop` and the failure tally in internal/reportengine/stops.go and its doc.go, the `End` account in internal/runproc/doc.go, the doc.go files of internal/shedverbs and internal/loomcli, and _lym/landing/summary.md (its claims about drivers and notices, and its blast-radius line)?"
---

The focus follows the paths a lym end takes to a loop, the readers of the resulting stop, and the tests and texts that describe them.
