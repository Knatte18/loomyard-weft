---
round: 1
focus:
  - "internal/landingshed (finalize.go, finalize_batch.go, finalize_hold.go): enumerate every path that moves the parent or merges a pull request (solo, batch leader, fixer return, PR retry, landed-beam landing) and settle whether each reads the holds under the parent lock right before the move, as D7 and PATTERN-landing ask."
  - "internal/landingshed: after a hold is found under the lock, trace the next pass (queue entry removed, keepOutOfBatches, waitForHold, fixer or attempt state, verify results) and settle whether the run returns to a correct wait, rejoins the queue after release, and can neither spin, stay left out, nor be taken by a batch leader while held."
  - "Held-run board status (loomcli/landinghold.go, holdWait in finalize_hold.go, boardengine status helpers): settle whether a status carrying the handle detail still reads as a Finalize run status to every reader, survives other status writers, and is restored after a driver dies or restarts during the wait."
  - "battencli (dobbyreads.go, dobbyreadrules.go, dobbynotice.go): settle whether every place count and the declared wait treat a held run as D7 asks, including a held run whose board status or wait record is stale or absent, and an unreadable board."
  - "The hold wait's stop conditions (finalize_hold.go, loomcli/reviewstatus.go): settle whether it honours each kind of pause D7 means, and whether the wait record it shares with the parent-lock wait stays truthful for each consumer of that record."
  - "boardengine cycle check (dependency.go): settle whether every write that can create a held-task or front-task edge to an action reaches checkCycle (adding holds, marking a task front, project membership, reopening an entry), and whether the fixed messages name the right cause."
  - "boardengine guards (actionhold.go, actionguard.go, replay.go, references.go, rename.go, prune.go): settle whether holds is handled everywhere depends_on is, for prune, removal, merge, rename, replay and the running/done locks, and whether additions are judged as D7 says."
  - "D9 and D3 surfaces (actionview.go, view.go, boardcli, hubview, brieftask.go): settle whether held tasks are marked as held on the row in every rendered place, and whether the failed line and the README and hub view read the holds as the record says."
  - "docs/overview.md, landingshed/template.yaml, docs/hub-view.md, the board entry spec, pattern/PATTERN-landing.md and PATTERN.md: check each statement against the code and the record's review-type acceptance criteria and declared PATTERN change."
  - "Tests in the diff, especially finalize_recheck_test.go, landingdeps_markdone_test.go and the edited dobby tests: settle whether each still checks what it says, and whether the D7 acceptance rows (held batch member, hold written during the lock wait, unreadable board, no run place, renamed held task) are covered."
---

Seed focus for round 1, set from the decision record, the commit list and a skim of the non-test diff.
The run has a decision record and no plan.
The entries name where to look and carry no verdicts.
