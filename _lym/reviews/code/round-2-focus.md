---
round: 2
focus:
  - "When WriteFailedStop returns an error in runLoop (internal/shedverbs/loop.go) and in loopExitStop (internal/shedverbs/loopwait.go), check whether the printed envelope is a stop both drivers refuse to re-step or re-launch: read decideDrive in internal/sheddriver/driverules.go (it reads kind, transient and loop.interrupt_policy, never error text) and the no-kind rule in contracts/stencils/shed/shed-template-driver.md, and settle whether an interrupted stop under the reinvoke policy, or a producer error stop, can still reach a re-step while the status file reads running."
  - "In unrecordedStopError (internal/shedverbs/loop.go), check which clause of the message is the trailing way forward that contracts/specs/refusal-spec.md defines, and settle whether it tells the reader to report the stop to the run's parent before any re-run, or instead ends with an embedded stop text whose own way forward says to re-run lym shed step --until-stop."
  - "Compare loop.detail on the two failed-write paths: runLoop builds it through stopDetail in internal/shedverbs/loopenvelope.go, loopExitStop in internal/shedverbs/loopwait.go builds its own; settle whether both say the status file went unwritten."
  - "Check that internal/shedverbs/doc.go, the runLoop, loopExitStop and unrecordedStopError comments, _lym/landing/summary.md and the commit messages describe what unrecordedStopError's text and the envelope actually carry, including the word order of the error and what makes the stop hard."
---

Every entry restates its sites; none caps severity or names a verdict.
