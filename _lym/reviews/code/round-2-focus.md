---
round: 2
focus:
  - "Net test-line growth: from `git diff --numstat be3f23f2937c9c6a520a7242363def84a1a4407f..HEAD`, settle whether the change still leaves the earlier part's review-range net (+324 in the entry's Seen section) above zero, and whether the reconcile test files (internal/fabricengine/*reconcile*_test.go) and the fabriccore tables (pull_test.go, replay_test.go, boltpull_test.go, reconcile_test.go, parenttips_test.go) were checked test by test for duplicates, each kept test being the only pin of its rule."
  - "Replay that empties a commit: settle whether any test at any tier replays a local commit that becomes empty only on origin's tip and checks that Pull reports the weft pulled with HEAD at origin's tip, and whether _lym/landing/summary.md states the answer accurately."
  - "Given-up lists in _lym/landing/summary.md: settle whether each given-up or kept-guard claim names a test that holds it, including the real-board seed-drop cover, which must be checked for whether its seed commit conflicts with upstream."
  - "Pull refusal in internal/fabricengine/codetipsettle_integration_test.go: settle whether a pull naming the wrong records-store directory still fails a test, and whether the removed assertions carry Loosened-Check trailers in the range."
---

The line-count table and the header of internal/fabricengine/pull_integration_test.go are worth a re-check against the final HEAD.
