---
round: 1
focus:
  - "internal/loomcli/circling.go circlingVerb and internal/shedarbiter/call.go handOnWith: the parent records its decision first and writes the overridden mark after. If the arbiter's call concludes as a hand-on inside that window, does withdrawClosedDecision withdraw the parent's fresh decision, or does the arbiter's own record or resume race it? Settle whether the ordering leaves a window that loses or contradicts the parent's decision."
  - "internal/shedarbiter/call.go: trace every path an attempt can end by once its strand is stopped (concludeWait after a stopped run, stopRunAndHandOn, timeout, the rerun or attach path, an applied resume). Does each path reach the overridden check in conclude or handOnWith, so the attempt ends as a hand-on with cause overridden and withdraws nothing? Does the in-flight marker get removed on each path?"
  - "internal/shedarbiter/call_test.go row 'an overridden attempt whose stopped strand is gone hands on as overridden' expects wantAttachAfter of 20 minutes. Settle whether a rerun over an overridden attempt still waits out the arbiter's deadline, which would contradict the board entry's ask that the stop hand on at once."
  - "Consumers of sheddriver hand-on causes (HandBackQuestionCause, the driver, dobby or tender classification, any switch over Cause* constants): does the new cause `overridden` get handled, or does an unknown cause fall into a failure or retry branch that keeps the run from handing the stop on to the parent?"
  - "internal/loomcli/circling.go settlerRefusal and the doc text in circling.go and doc.go: the new comments say any non-arbiter caller is the run's parent and that once the hold ends only the parent's call passes. Settle whether the code enforces that, or whether the prose claims an identity check the code lacks."
  - "internal/loomcli/circling.go preRun endArbiterAttempt: check that shedrun.ArbiterAttemptDir(target, shedrun.SelfRunID, marker.Attempt) names the same attempt directory the arbiter call reads when the verb runs from the prime with a slug, and that pairShuttleRunner(target) can stop a strand of the task worktree's run."
  - "_lym/landing/summary.md Merge danger: the diff adds an `overridden` mark file in the attempt directory and a new hand-on cause in the arbiter envelope, both read by the driver. Settle whether the `two-way` door holds under the rubric's record-format criterion, and whether blast radius `loom` covers the shed driver and arbiter packages the diff changes."
  - "Commit 1ff09bcd3 carries no Root-Cause trailer. Settle whether the board entry (issue #412) asks to fix a bug in the rubric's sense, which would make the missing trailer a finding."
---

The diff carries one commit that lets the parent's `circling accept` or `continue` pass over a live arbiter hold.
The verb records the decision, then marks the arbiter's attempt overridden and stops its strand.
Most of the risk is in concurrency between the parent's verb and the arbiter call.
The other risks are hand-on paths that might skip the overridden check, and new record values other code reads.
