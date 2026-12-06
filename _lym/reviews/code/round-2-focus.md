---
round: 2
focus:
  - "internal/gatecli/pair.go startScriptRun, fetch-first block: with no installed server and no previous one, a fetched build that fails its probe on the machine must stop with the machine-failure exit and message, and a fetched build that passed its probe but could not be installed must not be reported as a failed probe; settle whether each path's message and exit code name its real cause."
  - "internal/gatecli/pair_integration_linux_test.go TestStartScript: settle whether a test fails when the start script installs a fetched build over the installed server while a running farm server holds lymfarm.lock, and whether any test added for it is a broad test rather than one per case."
---

The focus entries name where to look; they do not limit what the review reports.
