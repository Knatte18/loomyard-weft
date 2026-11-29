---
round: 2
focus:
  - "In internal/fabricengine/originreads.go, OriginCodeTip keeps a reading per slug and reuses it while origin's records branch tip and code branch tip are unmoved: do the tests in internal/fabricengine/codetip_integration_test.go fail if either tip comparison is dropped, and do they cover origin having no remote-tracking ref for the code branch?"
  - "In internal/fabricengine/warpforward.go, HeadContains keeps an answer per worktree: do the tests fail if a moved HEAD or a different asked sha still gets the kept answer, and can HEAD movement during the walk, which internal/gitrepo/blobread.go resolves on its own, leave an answer kept under the wrong commit?"
  - "In internal/fabricengine/originreads.go, is every input of a kept code-tip reading either part of its key or stated as left out, including the config-derived anchor of the status record path, and do the doc comments of the exported functions say what callers get from the kept reading?"
  - "Compare the board entry's request to profile the overview under load, and its expectation that an unchanged poll costs almost nothing, with _lym/landing/summary.md and the per-frame reads left in internal/battencli/overview.go and OriginCodeTip: which claims about cost carry figures measured on the current code?"
---

The entries name the areas the diff's two caches and its cost claims rest on.
