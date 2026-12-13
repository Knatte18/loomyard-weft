# Mirror tenter's autorun and Go cache policy into lym's agent policy

`autorun-files-read-only-policy` · Note · enhancement

## Seen

`internal/autorunfiles` lists the files an editor or direnv runs on open: `.vscode/tasks.json`, `.vscode/settings.json`, `.envrc` and `.idea/`.
Finalize halts a change that adds or changes one until the operator runs `lym loom autorun-approve` from a host shell (agents-never-write-autorun-files).
A tented session can still write them in its worktree, where they run when the operator opens or enters the worktree before any landing.

A tented agent also shares the host's Go build and module caches (`~/.cache/go-build`, `~/go/pkg/mod`) with write access,
so it can plant a cache entry or an extracted module that a host build, such as lym's production build, then links.

lym's shipped policy `internal/tenting/agentpolicy/grants.yaml` must parse to the same policy as tenter's `cli/testdata/lym-agent/grants.yaml` at the tenter version go.mod requires (`TestAgentPolicy_MatchesTenterLymAgentTestData`),
so lym mirrors tenter's test data after a bump.

## Idea

Bump the tenter requirement in go.mod to a commit holding both of tenter's changes, and copy its lym-agent test data into `grants.yaml`:

- Autorun files (tenter 04df9a8): `read_only` entries under `${worktree}` for `.vscode/tasks.json`, `.vscode/settings.json`, `.envrc` and `.idea`, each with `missing: forbid`.
  A test holds `read_only` to cover every `internal/autorunfiles` pattern, so a new list entry fails until the policy covers it.
- Agent-own Go caches (tenter's agent-go-caches): grants on `~/.cache/lym-agent/go-build` and `~/.cache/lym-agent/go-mod` in place of the host caches,
  with `GOCACHE`, `GOMODCACHE` and a `GOPROXY` of `file://` over the host's module download cache, then proxy.golang.org, in `env.set`.
  tenter gives a grant on a missing path no rule, so lym creates both directories (`mkdir -p`) before every tented start, gate tier commands included,
  or go inside the session cannot open its cache.

Waits on: tenter's agent-go-caches landing; ten:orch mails its commit. That is no entry of this board.

No start guard is added here: under the shipped policy a guard refusing a start whose tent can write the autorun paths would stop every tented start until the entries land (decision of agents-never-write-autorun-files, 2026-12-13).
