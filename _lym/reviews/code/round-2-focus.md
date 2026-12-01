---
round: 2
focus:
  - "internal/farmserve/modules.go receiveModules: the server runs as root and the module cache directories belong to the run user. Settle whether any path of the install (stat, directory creation, file placement, ownership change) can act outside the module cache directory when a run has planted a symlink below it, and whether a file the cache already holds is kept."
  - "internal/farmserve/scheduler.go grantHeads and weigh: the cache measurement ramRoot.pressure walks every cache file. Settle whether it runs while the scheduler's mutex is held, and whether a request, cancel, release or report can wait on it. Also settle whether a trimmed mark set after a trim can outlive the queue it ran for."
  - "internal/farmserve/trim.go chooseTrim, moduleCacheItems and removeItem: settle whether the three-quarters-of-the-bound target is pinned by a test, whether each file below the module cache's download directory stays one trim item, and whether every item kind (build-cache file, prebuilt file, extracted module directory, log) is driven by a test."
  - "Tests added in this round: settle whether each fails when the behavior it names is broken, and whether any duplicates an existing test's coverage."
---

Round 1 left a BLOCKING symlink finding in the module install and a lock-scope finding in the scheduler open, with test gaps around the trim and the install's refusals.
