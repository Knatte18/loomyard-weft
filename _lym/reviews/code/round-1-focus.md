---
round: 1
focus:
  - "Deleted and folded tests under internal/loomcli (integration_parkedreeddown_test.go, smoke_bootstrapwiring_test.go, the landlocally, parentpush, landingdeps and smoke_prebootstrap rewrites): does each behaviour the old tests pinned stay covered at some tier, and does any assertion get widened or dropped without a Loosened-Check trailer?"
  - "New pure-decision code in internal/loomcore (beammembers, disagreeingseed, heldrecords, peerrecipe, replacedrecord, storedrecord) and internal/runpusher/parent.go: does each decision match the I/O code it replaced on every branch, including failure paths and the replaced-record snapshot edge from 2f48ed762, and does the I/O wrapper still feed it the same facts?"
  - "Shared hubs and tmux servers in the folded tests: can state leak between flow tests (branches, records, panes, ordering), and do the folded tests still check what their names and doc comments say?"
  - "Test economy: do the new tier0 tables in loomcore and runpusher/parent_decide_test.go duplicate each other or the broad flow tests, or compute expected values the way the code does?"
  - "Change description at _lym/landing/summary.md: do its before and after times for tier1 and tier2, two runs each, exist with figures from the final code, and do the stated numbers and test counts match the diff?"
  - "Commit-message trailers across the range: Root-Cause, Loosened-Check and Pattern-Departure where the diff fixes a bug (2f48ed762) or loosens a check; and any tooling names in repository docs or comments the diff adds."
---

Seed focus from the stat of the range and the decision record's goal: the rewrite moves decisions out of `internal/loomcli` into `internal/loomcore` and `internal/runpusher`, so behaviour parity and retained coverage are the main questions.
