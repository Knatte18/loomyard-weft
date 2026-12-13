---
round: 2
focus:
  - "Verbs run inside a tent: for each command line a stencil, relaunch line or driver can issue there, including `lym shed step <run-id> --until-stop` (internal/shedcli/cli.go, internal/loomcli/tented.go), `lym shuttle open` (internal/strandbroker/decidestart.go) and the arbiter (internal/loomcli/arbiter.go, internal/loomcli/brokerrun.go), does the request reach the broker, get admitted and succeed on the host?"
  - "internal/shuttleengine/brokered.go and stop.go: do failed starts, joins, stops and already removed strands behave for each caller as the in-process runner does, including the run directory and result fields a handle reports?"
  - "internal/loomcli/brokerrun.go runBrokeredUngatedStart: how are not-ready, unawaited, empty-prompt and no-output-file starts recorded, waited on and matched to live runs?"
  - "internal/loomcli/tented.go tentedStep and tentedResume: do exit codes and recorded settlements match what the host verbs do?"
  - "Where a test uses a fake broker or a locally refused command (TestRunner_Brokered, internal/creelcli/smoke_broker_test.go), does it exercise the path it claims to check?"
---
