# Remove all tenting from Loomyard, after tagging the code

`tenting-removal` · Note · enhancement, shuttle, gate, git, cli, docs

Loomyard drops all tenting while the new tenter is designed and built in the hub `ten`.
The old tenter is parked as `Knatte18/tenter-legacy`; the new one knows nothing of Loomyard.
`shuttle.tenting` is `false` in this hub, so its sessions and gates already run without a tent, and the removal changes nothing in daily use here.

The removal runs on Neve without the farm (operator, 2026-12-22): each of its tasks gets `beam.gate_host` `local`.

## Before anything is deleted

The orch tags the last commit that holds the tenting code as `before-tenting-removal` and pushes the tag, in this repository and in the Bolt one, which holds `_tenter/`.
The tag keeps what is wanted again later:

| What | Where |
| --- | --- |
| The git shim and its tests | `internal/gitshim`, `internal/gitshimcli` |
| The rules for git and the other requests from a tent | `internal/strandbroker`, `hostgit.go` and `hostgitrequest.go` in `internal/fabricengine` |
| The policies, which show what agents and tools turned out to need | `internal/tenting/agentpolicy`, `internal/tenting/hostgitpolicy`, `_tenter/` in Bolt |
| What each language needs in a tent | `internal/langtable/tent.go` |

## The steps, a task each

Every step leaves a tree that builds and passes its gates.
It deletes from `internal/tenting` what its own cut leaves unused, with the tests, docs, PATTERN entries, contracts and stencils that describe the part it removes.
Two parallel steps can meet in `internal/tenting`; the landing merges them.

| Step | Removes | Main paths | After |
| --- | --- | --- | --- |
| 1. The way out of a tent | the git shim, the strand broker, and the requests a tented session sends to the host | `internal/gitshim`, `internal/gitshimcli`, `internal/strandbroker`, the broker files of `internal/creelcli`, `internal/loomcli`, `internal/webstercli`, `internal/sandboxcli` | nothing |
| 2. The machine side | tenter in `lym machine`, the restore-bytes measurement, the network document and its test, the sandbox hubs' tent judge | `internal/machinesetup`, `internal/machinecli`, `internal/restorebytes`, `internal/tenternetdoc`, `internal/sandboxhub`, `docs/tenter-network.md` | nothing |
| 3. Code runs | the wrap around gate tiers, build steps, card Verify lines, drift, the hardener's dev deploy and the rename checks | `internal/gatecli`, `internal/gaterun`, `internal/cardverify`, `internal/driftengine`, `internal/hardencli`, `internal/languageconfig`, `internal/langtable`, `internal/sourceformat`, `internal/unusedimports` | nothing |
| 4. Sessions | the wrap around each LLM session, its account and login placeholders, and every value of `shuttle.tenting` | `internal/shuttleengine`, `internal/claudecli`, `internal/beamcli`, `internal/websterengine` | 1 and 3 |
| 5. The rest | the host git policy, every check of being inside a tent, `lym tenter`, `internal/tenting`, the tenter line in `go.mod`, and `_tenter/` in each hub's Bolt checkout | `internal/gitexec`, `internal/fabricengine`, `internal/githubclient`, `internal/creelengine`, `cmd/lym` and the packages that only ask whether they run inside | 1 to 4 |

Steps 1, 2 and 3 run in parallel.
Step 1 first checks whether anything uses the broker without a tent or the shim, and keeps that part.
Step 1 and step 3 both touch `internal/gatecli`: step 1 there takes only the broker's use in `farm.go`.
A hub whose config still sets `shuttle.tenting` must load after step 4, so the key is retired the way lym retires others.

## What stays

The notes on tenting, .NET and Landlock in `docs/research` stay where they are.
So does what protects without a tent; `docs/research/llm-code-run-unconfined.md` lists the paths:

- `internal/gitexec` overrides the hooks directory, `core.fsmonitor` and the programs a repository's config names;
- a worktree's config layer refuses executable and sourced-file keys;
- Go calls on a worktree run with `GOTOOLCHAIN=local` and `-mod=readonly`;
- task worktrees open in VS Code with no trust recorded.

## Done when

The tags are pushed, a search for `tenter`, `tented` and `tenting` finds only history and research records, and the gates pass.
