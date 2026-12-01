---
round: 2
focus:
  - "Engine tests under internal/fabricengine that the range deleted or trimmed: for each deleted assertion, does a fabriccore row's input reach the same behaviour, including engine-built messages, SkipGit and SkipPush options, and error-matching helpers such as pushFailuresOf?"
  - "internal/fabricengine/landing.go PrimeCodeRefusalStands: with only owed code-side records and a detached prime HEAD, does it still return false, nil without reading the branch, and does a test assert that it returns true, nil for a refused record?"
  - "builderCallCap in internal/fabricengine/builderbudget_test.go: does it match the current builder-call count of the engine tests after any restored tests?"
  - "Engine one-line delegates of moved rules (anchorJoin, normalizeWarpURL, warpURLTransportIdentity, listsLinkedWorktree, the rewriteKind alias) and fabriccore/recordslive.go: do any remain, and does each remaining core function decide something beyond returning its argument?"
---

The round-2 review covers the whole range again; the entries name where to look.
