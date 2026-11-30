---
round: 3
focus:
  - "Cards 6 and 7 (_lym/plan/06-lymfarm-runner-mode.md, 07-farmserve-runs.md): for every way a runner can end (clean exit, crash or SIGKILL, cancel, overdue, lost connection), which processes can still be alive, the prebuild's own process group included, when the run directory is removed and the slots are released, and can an escaped process holding stdout hang the wait?"
  - "Cards 7, 8, 9 and 12: for a run that ends before its runner starts (cancel or lost connection during the tree upload, a tree send that fails, a granted run that gets no FrameRunStart, a fallback or local reason on the caller), who releases the lease and slot and removes the run directory, and what bounds a stalled upload?"
  - "Card 7's unpack and the git init that follows it: can any entry in the tar stream, .git paths and symlinks included, cause a write outside the run's tree?"
  - "Card 6: on a farm whose runner PATH holds no go, what result does the caller get, both for a request that prebuilds and for one that does not (compare runnerCrash and failedOnShortage in internal/gatecli/tierrun.go)?"
  - "Cards 5, 12 and 13: can each tier1 farm row get a mounted RAM root under lymbin.StartFarm (internal/testkit/lymbin/farm_linux.go maps a non-zero uid), and does the mounted-tmpfs check stay correct when the directory lies on a tmpfs /tmp?"
  - "Cards 5, 7 and 9 test rows: does each row's setup survive until its assertion (the startup sweep, a stale pid file), can the fake timing it injects still let the connection it needs stand (internal/farmwire Timing.After), is each seam it sets reachable from the test, and does any row compare real time to a bound a loaded machine can reach?"
  - "Card 12's farmRoute against Decision D16 and the decision record's added entries: is every condition that keeps a tier or call local (memory_mb and --copies included) licensed, and do the memory fields in cards 1, 4 and 11 still have a caller that sends a non-zero value?"
  - "Cards 3 and 12 against Decision D12's acceptance criterion in _lym/discussion/decision-record.md: does some card plan a tier1 test showing the prebuilt binary's build identity carries the caller's revision and modified flag?"
---

Each entry covers an area where the plan's text is expected to change.
