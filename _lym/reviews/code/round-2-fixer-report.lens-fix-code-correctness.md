```yaml
lens: fix-code-correctness
outcome: reported
```

Scope: I checked the correctness of the F1 change to `listStoredSketches`, `raddleRow` and `runsOfStore`, and of the changed test row. I created no throwaway repositories.

No findings.

**`listStoredSketches`**, run step by step on the changed row:
- Before the walk, kappa is the tip store at index 0 and is unfiled.
- `store-kappa` (hour 70) holds kappa's store.json and its first parent `prune-iota` does not, so index 0 gets `filed` = hour 70 and kappa leaves the unfiled map.
- `prune-iota` (hour 60) deleted iota's store.json, so iota is appended at index 1, read at `store-iota`, and becomes unfiled.
- `store-iota` (hour 12) holds iota's store.json and `board-base` does not, so index 1 gets `filed` = hour 12.
- `board-base` changes nothing under `raddle`, so the walk skips it.
- iota then counts the tags at hours 30 and 65 (cost 3), and kappa counts hour 80 (cost 6).

**Failure of each call:** when the new read at `commit.Parents[0]` fails, the error is returned and nothing is half-set.

**A store directory at the tip with no store.json:** it stays unfiled. An older deletion of the same Sketch's store.json replaces its entry in the unfiled map, and that is harmless because `readStoreEntry` already drops the tip directory.

**Rewritten store.json:** the previous file sets no time. FileRaddle rewrites a store in place only for the same Sketch entry, since the slug guard refuses a new entry with the store's slug and another created stamp. So a rewrite is the same store, and keeping its original filing time is right.

**`runsOfStore` and `raddleRow`:** only names changed. The one caller in `ComputeRaddle` now passes `store.filed` for both the store's own time and the list of filing times.

**Real git against the fake:** the real Log diffs each commit against its first parent, as the fake does. It lists every file of a root commit, and the code skips root commits, so a store added in a root commit keeps a zero filing time.

**Tests:**
- The changed row failed against the old created-stamp bound: iota came out at 9 and kappa unlanded `p1`.
- The rows that call `storeSketch` now file at hour 20, before their parts land at hours 40 and 41, so they still count those runs.

Tool calls:
1. Read `changedPaths` and `writeRaddleStore`. The grep for `changedPaths` in `historyreads.go` found nothing, because the function is in `blobread.go`. My context lacked the store write's rewrite behaviour.
2. Read `changedPaths` in `internal/gitrepo/blobread.go`, to confirm the real Log diffs against the first parent. My context held only the fake's diff.
