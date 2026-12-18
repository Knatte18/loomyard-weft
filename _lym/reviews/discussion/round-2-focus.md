---
round: 2
exclude_lenses: []
focus:
  - "The test the acceptance criteria ask for on post and reply handing the gate the receiving machine: does it drive the real creelcli `slackBridge` (`internal/creelcli/daemon.go`) without a stand-in under `PATTERN-test-stand-ins`, can the `TestCreelCLI` daemon harness in `internal/creelcli/cli_test.go` carry each row the criterion names, and does each row fail when the gate is handed the wrong machine?"
  - "The meeting record the link route trusts: it is written by `link` and `dropLink` in `lymnet/peerservice/link.go`; after the peer service dies without running them (`Discovery.Run` in `lymnet/peerservice/discovery.go`, `RunPeerService` in `lymnet/farmserve/peerservice.go`), what bounds the time a post keeps passing the gate, and does the record state that bound or its acceptance with a reason? A liveness probe on `netdirs.PeerServiceLockName`, if the design relies on one, must be shown not to take the lock."
  - "The way forward after a link-route message comes back `bridge-unsettled`: does each named command show what it is said to show (`runList` in `internal/peercli/list.go`, the meeting read in `internal/peercli/join.go`), and does a step lead to the cause both when the link dropped and when the link held but `PeerMail.Deliver` in `internal/creelcli/peermail.go` returned an error, on a machine without Slack? `machineHoldWayForward` in `internal/creelengine/machinemail.go` words the current step."
  - "The refusals for a post with no usable link: for each state of the receiving machine's meeting (none, approved but not linked, linked but not taking mail), is the named way forward a step not already taken?"
---
