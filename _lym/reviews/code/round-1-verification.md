---
round: 1
entries:
  - key: owner-archive-shared-copy-masks-beam-only-rule
    status: closed
    finding: F1
    reason: "f31df403d deletes the prime's r and root tags from the code origin (ownerarchive_integration_test.go:70) and asserts exactly b's tag after the beam archives, so an extra r or root tag would be pushed again and fail; the v records check holds"
  - key: research-preamble-and-index-not-updated
    status: closed
    finding: F2
    reason: "83fb7ffd6 and cf6206b07 add the same clause, with the summary's figures, to the preamble outcome in test-git-call-sources.md and to its README.md index entry, with status and opening word still open"
---
