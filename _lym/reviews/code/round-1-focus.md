---
round: 1
focus:
  - "internal/viewcli/hubs_test.go TestListHubs against readPullRequest in internal/viewcli/runs.go: for each part the decision record's Goal names (the PR-Review gate, the AwaitsWord filter, the record paths, the A5 line on the inbox panel), would the new assertions fail if that part were broken or removed, or can they pass for another reason? Include the negative checks and the order of the reads around the record rewrite."
  - "internal/viewcli/hubs_test.go seedRun and seedHaltedRun: is the run seeded at PR-Review in a state a real run waiting there would have, and does the split leave the halted run's seeded state and its earlier assertions as they were? Do the moved and new comments still say what the code does?"
  - "pattern/PATTERN-github-auth.md, cmd/lym/ghguard_test.go and internal/testkit/prkit (doc.go, record.go): does the record seed stay within the import rule and the repository's other PATTERN files on test support and test stand-ins, do the added rule text, the pattern's summary line, the allowlist reason and the package doc agree with each other and with what the guard actually enforces, and does anything else in the repository that describes prkit or the rule need the same change (for example docs/research/no-fake-other-modules*, which records plans for prkit)?"
---

Seed for round 1.
The diff is small and confined to tests, test support and one pattern file, so the focus is on whether the new test discriminates and whether the chosen seed route is consistent with the repository's rules.
The decision record has only a Goal section: it leaves the route (test-support writer or landingshed export) to be decided.
