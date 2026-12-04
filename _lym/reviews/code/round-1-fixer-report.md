---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

All three findings change `internal/beamcli/dobbyintake_realgithub_test.go`, so they form one group and one commit, `7062967f7`.

- F1: the `ImportRequest` named `record` carries `Labels: []string{"enhancement"}`.
- F2: `authoredByOther` is deleted.
  `realPinnedAuthor = "Knatte18"` sits beside `realPinnedIssue`.
  The `ReadIssue` precondition also fails unless the issue's and its comment's author is `realPinnedAuthor`.
  The expected entry is `Untrusted: login != realPinnedAuthor`, and the test doc line is reworded as proposed.
- F3: `boardkit.InstallReplay(t)` runs after the token skip and before `hubforge.CopyHub`.

Verification: `GH_TOKEN=$(gh auth token) lym gate test --tier 4 ./internal/beamcli -- -run TestUnrecordedOpenIssuesOf_RealGitHub -v` ran and passed, through the after-record comparison.
`lym loom lint-comments` reported ok.

Red-check: `TestUnrecordedOpenIssuesOf_RealGitHub` ran and failed with the recorded-issue filter in `unrecordedOpenIssuesOf` broken (`!found || found`):
`after the board records #5 = [{Number:5 Untrusted:false}]; want []`.
The break was restored, and `git diff` then showed only the intended test-file change.
The trust-verdict assertion has no red-check of its own; the precondition fails loudly on an empty author.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
