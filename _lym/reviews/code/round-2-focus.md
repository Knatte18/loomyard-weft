---
round: 2
focus:
  - "internal/orchcli/watch_test.go, TestWatch_RecordsTheThresholdsOfTheConfigItLoads: settle whether the test writes orch.yaml, the config of another module (orchengine), by any route other than configengine.Set over that module's template, and whether it still fails when the WatchConfig call in internal/orchcli/watch.go is removed."
  - "internal/orchengine/watcher.go readReplies, branch where the cycle trigger is not soft: settle whether the code and the change description in _lym/landing/summary.md agree about what the orch is told when a defer is refused."
  - "_lym/landing/summary.md, section What changes: settle whether it names every behaviour the diff changes, including the beam window's orch line in internal/battencli/overvieworch.go drawing the thresholds the running watcher recorded."
---

Entries name where to look. Severity and verdict are the reviewer's call.
