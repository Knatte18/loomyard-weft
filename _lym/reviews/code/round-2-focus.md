---
round: 2
focus:
  - "internal/orchcli/start.go, renewOrchAccount: after a refresh or distill clear, which session id and run directory does the relaunch resume, given that the orch state (written by the watcher in internal/orchengine/watcher.go) and the shuttle run record (internal/shuttleengine) can each name a session?"
  - "internal/orchcli/start.go, renewOrchAccount and relaunchStrand, with RenewLaunchedAccount in internal/shuttleengine/claudeengine/accountrenew.go: for each failure point between the account record write and the new strand's launch, what do the run's account record, the account row and the running orch name afterwards, and does the next account check still move the orch?"
  - "internal/orchcli/start.go, startOrch's orchengine.StartRelaunch branch, and internal/orchcli/moveaccount.go, moveAccount: on which account does an orch with no live strand resume after the orch account setting changed, and does that match what the code and its doc comments say?"
  - "internal/orchcli/watch.go, the relaunch closure, against the relaunches from beam-up in start.go and from moveAccount in moveaccount.go: can two of them run at once or remove each other's strand, and does any lock arrangement among them deadlock or time out?"
  - "internal/claudecli/placeaccount.go, setPlaceAccount: when another config layer holds beam.account, or when starting the account move fails after the config write, does what the verb reports match the settings as they then resolve and as they were written?"
  - "Tests in internal/orchcli, internal/shuttleengine and internal/claudecli: which tests would fail if the detached move did not complete the relaunch after its caller exits, if Runner.RenewAccount or its wiring in internal/orchcli/cli.go broke, or if account set in a beam wrote a wrong task account?"
---
