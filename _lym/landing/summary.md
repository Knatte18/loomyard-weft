# Time the farm before and after shared caches; pin the trim check

`3bef79e21` let the farm servers of one `internal/gatecli` test binary share one directory per language's caches.
It landed with no before and after timing and no check that the farm's cache trim leaves the linked caches alone.
This change adds both: a research report and a test.

Nothing in the product code changes.

## What changes

- `docs/research/farm-build-store-timing.md` reports `internal/gatecli`'s full test run on Septim's farm, run twice at `85bfd4c7d` (the commit before the change) and twice at `3bef79e21`.
  Wall time was 63.5 s and 128.2 s before, 96.1 s and 73.0 s after; the means are 95.83 s and 84.57 s.
  The two runs of one commit differ by more than the means do, and other runs shared Septim during three of the four calls.
  The report concludes that no speed-up or slow-down stands above the spread of one commit's repeats.
- `docs/research/README.md` lists the report.
- `TestTrimLeavesTheCachesBehindSharedCacheLinks` in `internal/farmserve/trim_test.go` links every language's cache in a root to a shared directory.
  The shared files are older than the root's log.
  It forces a trim over a 1 MB bound, then checks that the trim ran, that every shared file stayed whole, and that every link stayed.
  It holds because `filepath.WalkDir` takes `os.Lstat` of the cache directory it starts at, so a link yields no item to remove.

## Design decisions

- The timing keeps to one input, one farm host and two repeats per commit, and counts a run only when its record's host is `septim`.
  Two repeats under uncontrolled load cannot settle a small change; the report says what a deciding comparison needs.
- The trim claim is pinned by a unit test that needs no farm or network rather than by code reading alone.

## To check by hand

- The timings were not rerun for this description; the figures are those in the report, taken from the per-run JSON records under `_bolt/.lym/gate/runs`.
- The report's `TestFarmRunSurvivesAStalledClientACutServerAndALostListener` and `TestFarmListenerLifeCycle` rows are the two moves it leaves unexplained; check that its wording does not claim more than two repeats show.
- In `docs/research/farm-build-store-timing.md`, check that the second `85bfd4c7d` run's wait behind a pending cache trim on the farm is stated as an uncontrolled load, since that run's 128.2 s wall is the outlier.
- In the same report, check that the per-test claim stays consistent with the table rows it cites, which move between repeats of one commit by as much as between the commits.

## Merge danger

**Door:** two-way
**Blast radius:** docs
