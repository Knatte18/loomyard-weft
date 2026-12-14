# Plan: Send a tented session's git writes through a git shim and a typed broker request

## Batches

- `01-git-shim-paths`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/tenting/gitshim.go`
  - Pattern departures: none
- `04-fabricengine-host-git-request`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/fabricengine/broadhostgitrequest_linux_test.go`, `internal/fabricengine/hostgit.go`, `internal/fabricengine/hostgitrequest.go`
  - Pattern departures: none
  - Signature changes: internal/fabricengine#embeddedRepositories: (worktree string, pathspecs []string) ([]string, error) -> (confined *gitrepo.Repo, worktree string, pathspecs []string) ([]string, error) (the card has it skip ignored directories through the confined handle, which the declared parameters do not reach)
- `05-strandbroker-git-rules`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/strandbroker/decide_test.go`, `internal/strandbroker/decidegit.go`
  - Pattern departures: none
- `06-broker-git-verb`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/strandbroker/client.go`, `internal/strandbroker/handler.go`
  - Pattern departures: none
- `07-gitshim-reading`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/gitshim/read.go`, `internal/gitshim/read_test.go`, `internal/gitshim/testmain_test.go`
  - Pattern departures: none
- `08-gitshim-run`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/gitshim/export_test.go`, `internal/gitshim/run.go`, `internal/gitshim/run_test.go`, `internal/gitshim/testmain_test.go`, `internal/gitshimcli/cli.go`, `pattern/PATTERN-cli-cobra.md`
  - Pattern departures: none
- `09-tenter-shim-grant`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/creelcli/smoke_broker_gitshim_test.go`, `internal/shuttleengine/doc.go`, `internal/tenting/gitshim.go`, `internal/tenting/tenting.go`
  - Pattern departures: none
- `10-shim-first-on-path`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/shuttleengine/fixture_test.go`, `internal/shuttleengine/tentaccount.go`, `internal/shuttleengine/tenter_test.go`
  - Pattern departures: none
