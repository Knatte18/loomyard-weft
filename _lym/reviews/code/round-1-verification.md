---
round: 1
entries:
  - key: slackpost-opening-slug-trailing-colon
    status: closed
    finding: F1
    reason: "Commit 715035d95 makes openingSlug in internal/creelengine/slackpost.go return strings.TrimSuffix(word, \":\"), which yields \"\" for a bare colon, and TestOpeningSlug has the Held, MergeReady, SplitReady and unkeyed severe-halt colon rows expecting fix-login, with the keyed row unchanged"
---
