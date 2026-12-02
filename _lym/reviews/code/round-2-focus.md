---
round: 2
focus:
  - "In internal/fabricengine/add.go `readBranches` and internal/prreview/review.go `Review`: does a review pair made with `OriginBranch` name its records branch so it cannot equal the author's `<head>-weft`, and does removal of that pair (`lym fabric remove`, `pairteardown.RemoveOrphanPair`, remoteteardown.go `pushRecordsBranch`) push nothing under the author's name?"
  - "In internal/prreview tests (head_test.go, review_test.go) and internal/battencli/leftoverpairs_integration_test.go: does any test answer for GitHub with hand-written content above the code that calls GitHub, or does every GitHub answer come from a recording naming its source, below `githubHeads`, per PATTERN-test-stand-ins?"
  - "In internal/prreview/review.go `Review`: when `Add` fails with `*fabricengine.ErrBranchExists`, does the caller see a remedy valid from the prime, and are `recordPair` and the add ordered so a probe cannot see a standing pair with no record?"
  - "In internal/battencli/leftoverpairs.go `DobbyOrphans` and internal/prreview/record.go `OpenReviews`: is a review pair of an open pull request kept, a closed one's torn down, a removed pair's entry never read again, and is the whole GitHub read pass bounded?"
  - "In pattern/PATTERN-pair-remote.md, internal/dobbyengine/doc.go, internal/fabricengine/doc.go and the change description's Merge danger section: do they state the orphan definition, the `OriginBranch` option and the blast radius the diff now makes true?"
---

Focus restates the sites the diff touches that a fix is likely to change.
