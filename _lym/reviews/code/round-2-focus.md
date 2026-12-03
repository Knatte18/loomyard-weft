---
round: 2
focus:
  - "Resume account stability under `beam.account: auto`: check every path that sets `ResumeSessionID`, including `ensureSession` in internal/landingshed/prsession.go and samplerRun.ensureSession in internal/loomshed/samplersession.go, and settle whether the transcript carry, the resume check and Prepare all resolve to the account that holds the session's transcript, including for session records written without a run directory"
  - "Reservation lifecycle in internal/shuttleengine/claudeengine (accountenv.go resolveLaunchAccount, sessionledger.go recordLaunch, accountswitch.go SwitchAccount): settle whether each take, release, renewal and removal leaves the machine-wide ledger and the run's account.json consistent on both success and failure paths"
  - "Dobby start admission (AdmitTaskStart in internal/battencli/accountpick.go, its caller in internal/beamcli/dobbydeps.go, admitStart and startReady in internal/dobbyengine/starts.go): settle what kind and model the reservation records against decision D10 of the decision record, and whether a task's recorded account wait matches the hold the view and log report"
  - "Tests in internal/shuttleengine/claudeengine/accountreserve_test.go: settle whether the acceptance criteria on interleaved admissions of one account, and on a taken reservation staying with one launch, are held by tests that would fail on a break"
  - "Prose against the code as it now stands: docs/overview.md's account passage (config key names written in full, the usage-limit switch behaviour), the doc and help texts across claudeengine, claudecli, battencli, boardengine, hubgeom and beamcli that say when `auto` picks an account, and the `## Merge danger` section of _lym/landing/summary.md"
---
