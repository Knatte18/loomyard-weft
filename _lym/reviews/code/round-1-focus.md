---
round: 1
focus:
  - "docs/research/farm-build-store-timing.md, Timing section: check the tables' figures against the run records under _bolt/.lym/gate/runs (host septim, slot wait, wall, package elapsed, queue at placement) and the per-test seconds against the runs' logs; settle whether each cited figure and the 'no change above the spread' conclusion follow from them."
  - "Same document, Method section: settle whether the four runs reached the changed path, that is, whether the before runs at 85bfd4c7d and the after runs at 3bef79e21 actually ran their commit's code, shown by a sign in the records or logs (commit, worktree path), not by the report's claim alone."
  - "Same document, 'The trim and linked caches' section: check the code reading against internal/farmserve (the trim's listing, its WalkDir start, linkSharedCaches); settle whether a cache directory that is a link yields no item, and whether the 'removes only what the root held at the cache's name' claim holds."
  - "internal/farmserve/trim_test.go, TestTrimLeavesTheCachesBehindSharedCacheLinks: settle whether it would fail if the trim followed a link at a cache directory, whether its bound and sizes make the trim reach the log as the comments say, and whether it duplicates a test already in the package (TestTrimRemovesEveryKindOfItem and its neighbours)."
  - "The report's quoted facts and header: settle whether the 'commit:' field, the 'passed on e9aa47b9b' sentence and the named failing test are accurate against the commits and the logs, and whether the document names tooling in prose a repository document should not (the 'by:' line, 'darn writer', 'the gate's run records') against how the neighbouring docs/research entries word these."
  - "docs/research/README.md: settle whether the new index entry follows the neighbouring entries' format and its outcome wording matches the report's status and outcome."
---

The diff is one research report, its index line and one tier0 test.
The decision record's added entry bounds the work: four tier2 calls, septim-only counting, one tier0 test for the trim check, no other runs.
