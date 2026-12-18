---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1, F3 (`pattern/PATTERN-one-job-text.md`): the first rule bullet now says every other text that needs the job's rules includes the fragment or names the verb or spec, and restates none of them.
  The `Bound:` bullet now says the scan cannot tell a raised or added entry of `repeatedLineList` from one listed when the scan began, so review holds the list closed.
- F2 (`pattern/PATTERN-heddle-instructions.md`): the carrier list names "a fragment the stencils include" before the spec item.
- F4 (`contracts/stencils/jobtexts_test.go`): the `phrases` field comment says each phrase is written in lower case and matched against the lower-cased sentence.
- F5 (`contracts/stencils/jobtexts_test.go`): the `jobPhraseRows` doc comment now reads "a text its owns function rejects".
- Self-check fix (`contracts/stencils/jobtexts_test.go`): the `jobPhraseSentences` doc comment claimed case-insensitive matching, the same wording F4 corrected; it now says the lower-cased sentence is matched and each phrase is written in lower case.
  Committed separately, since the file was already changed by an earlier commit.

No test was added or changed, so no red-check applied.
`lym gate test --guards ./contracts/stencils` passed before each commit round (148 tests in tier0, guards in tier0 and tier1 all green), and `lym loom lint-comments` reported no findings.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: the `jobPhraseSentences` doc comment kept the case-insensitive claim; fixed.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
