---
round: 1
focus:
  - "internal/fabricengine/replay.go endedWalkFloor and its two callers in bolt.go: does the record's condition for keeping the read under the locks hold on every local-commit shape the pull and replay paths can reach (a merge among the local commits, more than one non-local first parent, a parent that is not on origin's first-parent chain, a squash realign with no twin)? Settle for each whether a slug the ledger never held is walked a bounded distance."
  - "readEndedHistoryPage appends the floor and reads its ledger as history: when the floor is not an ancestor of the tip walked (diverged or folded origin, or the twin case), where does git's ^floor stop the walk, and can the floor's own ledger decide a slug that origin's history would decide differently?"
  - "The floor's premise that its ledger stands for every older commit: can a run origin ended and pruned before the floor, then changed again by a local commit, now read as not ended and be replayed where it was set aside before? Judge this against the record's ruling on undecided slugs."
  - "The readEndedSet callers that pass an empty floor (pull.go weftEndedByOrigin, pushclassified.go goneEntryEnded, landing.go landingRunDone, originreconcilemoves.go readOriginEnded): which run under the board lock or the push lock, or on the `lym fabric pull` path, and can a never-held slug still walk the whole ledger history there?"
  - "bolt.go readEndedCandidates and boltrealign.go realignOrReplayBoltOntoUpstream: do the decision pass and the replay that acts on it derive the same floor, and so the same ended set, from the same repository state? Check how each chooses the twin."
  - "replay.go page continuation and gitrepo.FirstParentPathCommits with limit and floor: does paging across endedHistoryPageSize drop, repeat or prematurely end the history (overlap drop, short-page test, merge commits, commits that delete the ledger file), and does git's path walk agree with the former go-git Log on which commits it lists?"
  - "Test coverage of the changed behaviour: which test fails if the floor is computed wrongly, ignored, or the paging past one page breaks, or if a never-held slug again walks the whole history?"
---

Seed pass over the two commits in the range. The record has no plan, so scope is measured against the record's Goal fix bullets and the parent's added decision that replaces the third one.
