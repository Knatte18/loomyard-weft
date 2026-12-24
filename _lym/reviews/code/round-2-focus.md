---
round: 2
focus:
  - "In the Actions closure of landingHoldDeps (internal/loomcli/landinghold.go), with Store.Load and ReadTasks (internal/boardengine) behind it: can any state of board.json (absent, empty, garbled, or changing under a pull) let a held run land, given D7 says a failed board read never lets the run through?"
  - "In internal/landingshed/finalize_batch.go, the hold read in batchMember.stands and the stopForHold call in landPrefix: does a test fail when either one is removed?"
  - "In waitForHold (internal/landingshed/finalize_hold.go) and the queue store (internal/landingqueue/queue.go): what queue entry does a run have after the hold ends, and can a change to it discard an outcome a batch leader wrote meanwhile?"
  - "Do contracts/specs/loom-status-spec.md (the waiting key and pause_after) and the help of lym loom pause (internal/loomcli/cli.go) agree with what waitForHold and parentLockWaiting (internal/loomcli/reviewstatus.go) do for a held landing?"
---
