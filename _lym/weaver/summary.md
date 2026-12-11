# Plan: Route every reed call a tented lym verb makes through creel's strand broker

## Batches

- `01-creel-broker-call`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/creelengine/server_test.go`
  - Pattern departures: none
  - Signature changes: plan:internal/creelengine_test#unknownVerbListener: func unknownVerbListener(t *testing.T, socketPath, refusal string) *atomic.Int64 -> func unknownVerbListener(t *testing.T, socketPath, hubPath, refusal string) *atomic.Int64 (the client refuses any answer whose hub path differs from its own, so the listener must echo the hub path); plan:internal/creelengine#Client.Broker: func (c *Client) Broker(verb string, request json.RawMessage, cap time.Duration) (json.RawMessage, error) -> func (c *Client) Broker(verb string, request json.RawMessage, retryCap time.Duration) (json.RawMessage, error) (the parameter name cap shadows the builtin; types are unchanged)
- `02-shuttle-brokered-runner`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/shuttleengine/brokered.go`, `internal/shuttleengine/brokered_test.go`
  - Pattern departures: 2: shuttle-brokered-runner: PATTERN-shuttle-provider-seam — the brokered join takes a run as finished only on the host runner's recorded result, whose own shuttle loop applied the negative finish after allOutputFilesExist; the join's ended, absent and capped exits are mechanism failures audited in the completion-signal tripwire.
- `03-strandbroker-client`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/loomcli/brokerrun.go`, `internal/strandbroker/client.go`, `internal/strandbroker/client_test.go`, `internal/strandbroker/rundir.go`
  - Pattern departures: none
  - Signature changes: plan:internal/loomcli#loomCLI.runBrokeredUngatedStart: (location *lymcwd.Location, request strandbroker.RunRequest, prompt string) strandbroker.RunResult -> (location *lymcwd.Location, dir string, request strandbroker.RunRequest, prompt string) strandbroker.RunResult; loomCLI.runBrokered gained the same dir parameter after ctx (the runner writes strand.json in the broker run directory, which neither function was handed)
- `04-reed-access-seam`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/shuttleengines/access.go`, `internal/shuttleengines/access_test.go`, `internal/webstercli/cli.go`, `internal/webstercli/tentedrun.go`
  - Pattern departures: none
- `06-batten-burler-weaver-through-seam`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/battencli/cancelcmd.go`
  - Pattern departures: none
- `08-loom-through-broker`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/loomcli/arbiter.go`, `internal/loomcli/tented.go`, `internal/shedarbiter/call_test.go`
  - Pattern departures: none
  - Signature changes: plan:internal/loomcli#loomCLI.tentedStep: func (c *loomCLI) tentedStep(cmd *cobra.Command, args []string) int -> same (unchanged; listed only to say it resolves its own location, since the pre-run has not armed c.location yet)
- `09-creel-parent-from-daemon`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/creelengine/server.go`
  - Pattern departures: none
- `10-tented-reed-orch-verbs`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/orchcli/tented.go`, `internal/reedcli/tented.go`
  - Pattern departures: none
- `11-broker-docs-pattern-tmux`: done after 2 attempt(s)
  - Files changed outside its targets: `internal/creelcli/smoke_broker_test.go`, `internal/loomcli/brokerrun.go`, `internal/shuttleengine/brokered.go`, `internal/shuttleengine/brokered_test.go`
  - Pattern departures: none
  - Signature changes: plan:internal/creelcli#brokerHub.tented: func (h *brokerHub) tented(t *testing.T, pane string, argv ...string) (int, string) -> same, unchanged; startTented and tentedCall.wait were added beside it so a step can watch a call that waits out its cap (a step needs to watch a call that waits out its keep-warm cap)
