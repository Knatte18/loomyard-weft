# Remove all tenting from Loomyard, after tagging the code

`tenting-removal` · Note · enhancement, shuttle, gate, git, cli, docs

Step 3 of the plan in GitHub issue #537: Loomyard drops all tenting while the new tenter is designed and built in the hub `ten`.
The old tenter is parked as `Knatte18/tenter-legacy`.
The new one is designed in `docs/design.md` of `Knatte18/tenter` and knows nothing of Loomyard.

The work needs heavy gates, so it starts when the farm is back.

## Before anything is deleted

Tag the last commit that holds the tenting code as `before-tenting-removal`, and push the tag.
`_tenter/` lies in the Bolt repository, so tag that one too.
The code took long to get right and is needed again:

| What | Where | Needed for |
| --- | --- | --- |
| The git shim and its tests | `internal/gitshim`, `internal/gitshimcli` | reference only: the new tenter has no git door in its first version |
| The rules for git and the other requests from a tent, with their tests | `internal/strandbroker`, `hostgit.go` and `hostgitrequest.go` in `internal/fabricengine` | Loomyard's own guard, should it use tents again |
| The policies, which show what agents and tools turned out to need | `internal/tenting/agentpolicy`, `internal/tenting/hostgitpolicy`, `_tenter/` in Bolt | the new tenter's tool table |
| What each language needs in a tent | `internal/langtable/tent.go` | the new tenter's tool table |

## What goes

Afterwards nothing in Loomyard depends on tenter or knows of it. Remove:

- `internal/tenting`, the policies it ships, `lym tenter`, and `shuttle.tenting` with all its values, `shim` included;
- the git shim and the strand broker.
  Check first whether anything uses the broker without a tent or the shim, and keep that part;
- the tenter wrap around gate tiers, build steps, card Verify lines, Drift, the hardener's dev deploy and the rename checks;
- the host git policy, and the tenter parts of `lym machine`, `internal/restorebytes` and `internal/sandboxhub`;
- the tests, docs, PATTERN files, contracts and stencils that describe tenting;
- the `github.com/Knatte18/tenter` line in `go.mod`;
- `_tenter/` in each hub's Bolt checkout.

## What stays

The notes on tenting, .NET and Landlock in `docs/research` stay where they are.
So does what protects without a tent; `docs/research/llm-code-run-unconfined.md` lists the paths:

- `internal/gitexec` overrides the hooks directory, `core.fsmonitor` and the programs a repository's config names;
- a worktree's config layer refuses executable and sourced-file keys;
- Go calls on a worktree run with `GOTOOLCHAIN=local` and `-mod=readonly`;
- task worktrees open in VS Code with no trust recorded.

## The operator decides before this lands

- The go-ahead for sessions and local gates to run without a tent until the new tenter is in use.
- Whether unfinished tasks that touch tenting, such as `tenter-start-label-attribution`, land or are dropped.

## Done when

The tags are pushed, a search for `tenter`, `tented` and `tenting` finds only history and research records, and the gates pass.
