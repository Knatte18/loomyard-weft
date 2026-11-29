---
round: 2
focus:
  - "internal/shedverbs/loop.go (the immediate transient re-step) against internal/sheddriver (the bounded rule rows): how many times can a producer start before hand-back for each transient class (agent-start, board-claim, strand-lost, fixer-fork), and does every caller of the loop, the Go driver and any other, keep the retries the decision record grants it?"
  - "internal/sheddriver/driverules.go lymClassOf and Stop.Key: for each combination of loop state, stop kind and OK flag, is the Stuck cause of the newest history entry read only for a stop that entry describes?"
  - "A lost strand inside a seat run (internal/seatengine StartError strings and outcome values, multillm.go): does ErrStrandGone reach the producer and decideDrive as a typed error with its transient class, or is it flattened to text on the way?"
  - "Board claim retry (claimBoardEntry, writeOwners and SetOwners in internal/boardengine): when the claim is already committed locally, or committed and pushed, does a board sync followed by a re-step of Worktree-Create succeed?"
---
