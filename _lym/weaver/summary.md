# Plan: Run tented merge steps and Master's reset on the host on the own branch

## Batches

- `01-lymdirs-host-dirs`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/gitexec/confine.go`, `internal/gitexec/gitexec.go`, `internal/gitexec/wrapped_unix_test.go`, `internal/tenting/hostgit.go`
  - Pattern departures: none
- `03-gitrepo-own-branch-plumbing`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/gitrepo/merge.go`, `internal/gitrepo/ownbranch.go`, `internal/gitrepo/ownbranch_integration_test.go`, `internal/gitrepo/push.go`, `internal/gitrepo/remoterefslock.go`
  - Pattern departures: none
- `06-fabriccore-own-branch-rules`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/fabriccore/hostrun.go`
  - Pattern departures: none
- `07-fabricengine-host-git-verbs`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lym/uncontainedwrite_test.go`, `internal/fabricengine/destroy.go`, `internal/fabricengine/hostgit.go`, `internal/fabricengine/pairbranch.go`, `internal/fabricengine/tentfile.go`, `internal/fsx/below_linux.go`, `internal/fsx/below_other.go`, `internal/lock/flock_linux.go`, `internal/lock/lock.go`, `internal/lock/nofollow.go`, `internal/testkit/lymbin/tenter_linux.go`
  - Pattern departures: none
- `08-fabricengine-host-merge-steps`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/fabricengine/broadhostgit_linux_test.go`, `internal/fabricengine/broadhostmerge_linux_test.go`, `internal/fabricengine/broadrig_test.go`, `internal/fabricengine/hostmerge.go`, `internal/state/state.go`
  - Pattern departures: 8: Run the merge steps on the own branch through host-git plumbing: PATTERN-tolerant-records — the card has a host run keep no undeclared key of the merge record or the correspondence index it replaces; both keep them, encoded by internal/state and written without following a link
- `09-broker-gated-args`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/shuttleengine/brokered.go`, `internal/shuttleengine/brokered_test.go`, `internal/shuttleengine/tenter_test.go`
  - Pattern departures: none
- `10-strandbroker-host-kinds`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/strandbroker/decide_test.go`, `internal/strandbroker/decidestart.go`, `internal/strandbroker/refusal.go`
  - Pattern departures: none
- `12-webster-reset-host-run`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lym/filelength_test.go`, `internal/fsx/below_linux.go`, `internal/runplan/report.go`, `internal/shuttleengine/claudeengine/audit.go`, `internal/shuttleengine/claudeengine/audit_spawnboundary_test.go`, `internal/shuttleengine/claudeengine/audit_streaming_test.go`, `internal/webstercli/hostreset_test.go`, `internal/webstercli/reset.go`, `internal/websterengine/auditengine.go`, `internal/websterengine/git.go`, `internal/websterengine/gitfake_test.go`, `internal/websterengine/gitwrap.go`, `internal/websterengine/gitwrap_test.go`, `internal/websterengine/gitwrap_unix_test.go`, `internal/websterengine/reset.go`, `internal/websterengine/runlevel.go`, `internal/websterengine/runplan.go`, `internal/websterengine/state.go`
  - Pattern departures: none
- `13-broker-run-host-kinds`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lym/main.go`, `internal/creelcli/smoke_broker_hostruns_test.go`, `internal/creelcli/smoke_broker_test.go`, `internal/fabriccli/tented.go`, `internal/loomcli/brokerrun.go`
  - Pattern departures: 14: Refuse or route lym fabric's code-store writes inside a tent (fix): PATTERN-test-isolation — the card has fabriccli import creelcli for the broker dial, which puts creelcli in fabriccli's dependency set while creelcli's tests import hubforge; cmd/lym installs the dial instead
