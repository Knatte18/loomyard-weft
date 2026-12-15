---
round: 1
focus:
  - "internal/orchengine/watcher_config.go, watcher.go, watchloop.go: does the watcher re-read the orch thresholds (soft/hard) after start, on each tick or on file change, so a `lym config orch` change takes effect without a restart? Check the error path when the config is unreadable or invalid mid-run, and that the new thresholds reach every place the cycle trigger is decided."
  - "internal/orchcli/status.go, watch.go, internal/orchengine/state.go, pause.go: does `lym orch status` print the thresholds the running watcher is using, rather than the config file's, so a difference shows? Check how the watcher publishes them and what status shows when no watcher runs or the published values are stale."
  - "The issue's Related section (a defer reply to a hard request answers ok: true): does the diff handle it, or is it left out? Settle whether this is in scope against the decision record, which has empty Scope and Decisions sections, and whether the diff's own departures are explained in commit messages."
  - "Tests in internal/orchengine/watcher_config_test.go and internal/orchcli/cli_test.go: do they exercise the reload of changed thresholds and the status output, or only the unchanged path? Check that assertions would fail on the old start-time-only behaviour. Also check the cmd/lym/filelength_test.go change for a loosened check."
---

Round 1 seed. The decision record holds only the imported issue #464, with empty Scope, Decisions and Acceptance sections, so the issue's suggested fixes are the answer key. The focus entries cover the three suggested fixes and the related defer problem.
