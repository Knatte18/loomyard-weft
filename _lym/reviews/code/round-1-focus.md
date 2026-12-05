---
round: 1
focus:
  - "internal/lymtemp/run.go and doc.go: the record asks for a test-only shared-cache flag and leaves production unchanged; settle whether the `remove` change is licensed by the record, or is a production change beyond its scope."
  - "internal/farmserve/ramroot.go `linkSharedCaches` and serve.go `prepareRAMRoot`: settle whether the sweep, the cache trim and any other walk of the root follow or delete through the new links, and whether servers starting at once can race on the link's remove and create."
  - "cmd/lymfarm/main.go: settle whether `-test-caches` takes effect only beside `-test-root` as `farmwire.TestCachesFlag` documents, and whether a non-test server can reach `SharedCaches`."
  - "internal/gatecli/farmrun_integration_linux_test.go and the other gatecli test edits: settle whether every test farm server of one binary gets the one shared directory, made once as `sharedFarmToolchains` is, and whether any existing assertion is widened or removed."
  - "_lym/landing/summary.md: check each claim, in particular any before and after figures for the measured farm tier runs, against the diff and the commit message, and check the `## Merge danger` door and blast radius."
---

Seed focus from the decision record and a read of the diff; the reviewer judges the whole range.
