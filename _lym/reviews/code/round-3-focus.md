---
round: 3
focus:
  - "internal/reportengine/raddle.go (runsOfStore, listStoredSketches, ComputeRaddle): when two raddle stores, one removed and one at the tip or both removed, have filed the same part slug, does each store's row count in ActualUSD only the archive-tag runs made while that store owned the slug, and list only its own unlanded parts? Settle where the time bound for each store comes from and whether it reflects when the store was filed rather than when its Sketch entry was created (RaddleStoreEntry.Created is set from RaddleFiling.Created in internal/boardengine/raddlefile.go). Cover a Sketch created before an earlier store was filed but raddled after it, and a part run landed after the earlier store was pruned."
  - "internal/reportengine/raddle_test.go: does a test row use filing order that differs from Sketch creation order, so that it would fail if the bound came from the Sketch's created stamp?"
---

The only gating question left is which time bound attributes a reused part slug's runs to a store.
