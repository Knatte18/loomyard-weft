---
round: 1
focus:
  - "internal/fabricengine/tentrecords.go, hostbolt.go, hostrecords.go, hostgitrequest.go: does the host-side locking for Bolt board commits and pulls take locks in an order that cannot deadlock with the board and records write locks the tented verb already holds (the Idea's stated requirement)?"
  - "internal/strandbroker/decidegit.go, handler.go, request.go and decide_test.go: do the host-side rules for Bolt board commit-of-paths and Bolt/records pulls reject paths outside the board, refs and remotes outside the records store, and any option that widens what a tented session can write? Do the tests cover the refusals as well as the accepts?"
  - "internal/fabricengine/bolt.go and recordsgit.go: does the seam take the broker route inside a tent for every Bolt commit and pull entry point (Bolt.Pull, PullThenCommitWritten, PullWeft, boltreplay, realign), and keep the direct git route outside a tent? Is any caller of the roughly 45 outside fabricengine left on a direct write?"
  - "internal/creelcli/hostrecords.go and cmd/lym/main.go: do the creelcli host-side wiring and the main.go change agree with the broker request shape in strandbroker/request.go (field names, verbs, error handling)?"
  - "pattern/PATTERN-tent-git-writes.md, pattern/PATTERN-strand-broker.md, PATTERN.md, docs/overview.md, and the doc.go files: do the declared PATTERN changes match what the code now does, and do package docs and comments follow the repository's comment conventions?"
  - "internal/fabricengine/broadhostgitrequest_linux_test.go: do the changed and added tests still check what their names say, with no loosened assertions, and is there no redundant test coverage?"
---

Seed rationale: the decision record is only a Goal section, so the answer key is the Seen and Idea text. Focus follows its three asks: broker request extension with host-side rules, the fabricengine seam, and deadlock-free locking.
