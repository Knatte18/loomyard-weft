---
round: 1
focus:
  - "tools/deploy/main.go `run`: trace every point where the checkout's HEAD or working tree can move between `pushedGate` and the end of `go build` (the pull or a Finalize of a later landing, `syncPlugins`, `readHubFarms`). Settle whether the signed commit, the plugin tar, the lym stamp and the compiled sources are sure to come from one commit, and whether `readReleaseSource`'s stated precondition that HEAD is `commit` holds."
  - "Against the record's Expected: when the stamp check in `signRelease` refuses with `deploy again` under a Land row, follow `internal/battenshed/land.go` `deploy` and settle whether that row still halts although a later landing covers its commit."
  - "The record also asks that two landings' deploys never run over each other. Settle whether the existing land lock (`LandLock`, `shedrun` paths) or anything else already guarantees this for every way two deploys can start on one machine, or whether the diff leaves that part of the answer key unmet."
  - "The release gate in `run` executes `lym gate test` in `root` after the commit was read. Settle which tree it tests when HEAD has moved meanwhile, and what that means for signing the earlier commit."
  - "tools/deploy/releasesource_test.go: settle whether any test would fail if `run` went back to reading the release after the build and gate, and whether the new test's doc comment claims more than it exercises."
  - "Check the statements about what a production deploy releases and when it refuses (tools/deploy/doc.go, the changed comments and refusal texts, docs/overview.md, docs/gate-farm.md) against the new behaviour. Also check the Root-Cause trailer of the `deploy:` commit and the two test-fix commits' accounts against their diffs."
---

Seed for round 1, set from the decision record and the committed diff. No findings have been judged yet.

The record's Scope, Decisions and Acceptance sections are empty, so its Goal and Expected are the answer key.
