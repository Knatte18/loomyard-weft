---
round: 1
focus:
  - "internal/loomshed/aheadcheck.go, startOver, removeRecord and writeVerdict: trace a failure or crash between the record write or removal and the SetAheadOf call, including a failed push or an unreachable origin. On the next call, including the every-dependency-landed path and the yield path, does the board's ahead_of end up matching the record, as D2 and D9 require?"
  - "internal/loomshed/aheadcheck.go with internal/shedrecipe/entries_aheadcheck.go: can a verdict file, snapshot or record left by an interrupted or earlier pass be taken as this pass's result? Check what removes the verdict file when no record holds a verdict, and what the session producer and its gate do when the file already exists."
  - "The yield path (awaitApproval, takeSnapshots): follow a real Yield through the shed and drive code for this row. Are the uncommitted record and snapshots it leaves under the durable directory accepted by whatever checks the tree before the re-call, and does the first-yield time survive to that re-call?"
  - "writeSnapshot and aheadSnapshot: does planparser.ParsePlan on a copy of only the top-level plan files report approved for every real approved plan layout? Which faults (a parse error, a missing file, an anchor or read error from PairRecordsSnapshot) end up as unapproved, a hard error or Stuck, and does each match D2?"
  - "internal/loomrecipe/names.go PastPlanApproval with loomcli countsAsPlanned and peerRecipe: for each recipe and each run status a dependency past approval can hold (rows reached only by on_stuck or reroute, ring and fixer rows, the park rows, composed tapestry rows), does the answer match what the answer key means by counting as planned?"
  - "internal/fabricengine/recordsreads.go pairRecordsTip: is the choice between local and origin tip right when the dependency's worktree is present but broken, half torn down, or its branch is missing? Is every unreadable-tip case wrapped in ErrRecordsTipUnreadable, and does the Stuck's way forward (lym fabric pull, then lym loom resume) clear each of them?"
  - "internal/boardengine ahead_of: walk every writer and every path that ends or replaces a run (cancel, discard, landing, upsert of an existing entry, merge, rename, removal, replay onto a moved origin where one side cleared the status). Does each keep or clear the field as D9 says? Can SetAheadOf's refusal of a non-run status fail a run that is legitimately at Ahead-Check?"
  - "The two Loosened-Check trailers on commit 0caa6c5a0: read the changed TestWire_EverySeamFilled tests. Does each trailer name a measured cause, and do the loosened assertions still catch an unwired seam?"
  - "_lym/landing/summary.md against the diff: check each claim, and whether the Merge danger door and one-word blast radius cover the board format change and what else the diff can break."
---

The answer key is the decision record alone; there is no plan directory.
The entries concentrate on the producer's state across failures and re-calls, the dependency judgement and snapshot read, and the lifetime of the new board field.
The goal entry leaves the goto refusal after a code commit, the park at Ahead-Await and the re-call past the respawn cap to a later part.
