# Time the shared test-farm caches, and pin the trim's linked caches

`3bef79e21` lets the farm servers of one `internal/gatecli` test binary share one directory per language's caches, linked from each server's RAM root.
It landed with no before and after timing, and with no check that the farm's cache trim leaves those linked caches alone.
This change records both, in a new study at `docs/research/farm-build-store-timing.md`, and pins the trim's behaviour with a test.

## What changes

- `docs/research/farm-build-store-timing.md` reports four runs of `internal/gatecli`'s slower test suite on Septim's farm:
  two at `85bfd4c7d`, the commit before the change, and two at `3bef79e21`, each from a worktree reset to that commit.
  Wall times were 63.5 s and 128.2 s before, and 96.1 s and 73.0 s after.
  The two runs of one commit differ by more than the means of the two commits do,
  and other runs shared Septim during three of the four, so the study finds no speed-up or slow-down that stands above that spread.
  It also tabulates the farm-starting tests' own times per run.
- `docs/research/README.md` lists the study under the gate topic, with status `open`.
- `TestTrimLeavesTheCachesBehindSharedCacheLinks` in `internal/farmserve/trim_test.go` links every language's cache in a RAM root to a shared directory,
  forces a trim over the bound, and checks that the trim ran while every shared file and every link stayed.
  The study gives the code reading behind it: `filepath.WalkDir` takes `os.Lstat` of the cache directory it starts at,
  so a linked cache yields no item to trim.

## Design decisions

- The timing compares the exact commits before and at the change, so later commits on `main` stay out of it.
- Only runs whose record names Septim as the host count; all four did.
- The study's cap was two runs per commit on one farm host, which is too few to separate the change from the farm's load.
  The study says what a comparison that could show the change needs: an idle farm for every run, or more repeats.
- Every run failed `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` on both commits,
  because `newuidmap` may not write `uid_map` on Septim; the failure is unrelated to the shared caches.

## Merge danger

The change adds one test and two documentation files; no production code changes.

**Door:** two-way
**Blast radius:** farmserve
