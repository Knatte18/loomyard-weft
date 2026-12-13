## Goal

```markdown
## Seen

`internal/autorunfiles` lists the files an editor or direnv runs on open: `.vscode/tasks.json`, `.vscode/settings.json`, `.envrc` and `.idea/`.
Finalize halts a change that adds or changes one until the operator runs `lym loom autorun-approve` from a host shell (agents-never-write-autorun-files).
A tented session can still write them in its worktree, where they run when the operator opens or enters the worktree before any landing.

A tented agent also shares the host's Go build and module caches (`~/.cache/go-build`, `~/go/pkg/mod`) with write access,
so it can plant a cache entry or an extracted module that a host build, such as lym's production build, then links.

The shipped policy's `lym-state` grant reads all of `~/.local/state/lym`, `lym-credentials` included,
and lym refuses every start whose tent can read that directory, so under the shipped policy no tented session starts (found in lyt's tented trial).

lym's shipped policy `internal/tenting/agentpolicy/grants.yaml` must parse to the same policy as tenter's `cli/testdata/lym-agent/grants.yaml` at the tenter version go.mod requires (`TestAgentPolicy_MatchesTenterLymAgentTestData`),
so lym mirrors tenter's test data after a bump.

## Idea

Bump the tenter requirement in go.mod to tenter's tag `v0.4.0`, and copy its lym-agent test data into `grants.yaml`.
The test data then holds:

- Autorun files: `read_only` entries under `${worktree}` for `.vscode/tasks.json`, `.vscode/settings.json`, `.envrc` and `.idea`, each with `missing: forbid`.
  A test holds `read_only` to cover every `internal/autorunfiles` pattern, so a new list entry fails until the policy covers it.
- Agent-own Go caches: grants on `~/.cache/lym-agent/go-build` and `~/.cache/lym-agent/go-mod` in place of the host caches,
  with `GOCACHE`, `GOMODCACHE` and a `GOPROXY` of `file://` over the host's module download cache, then proxy.golang.org, in `env.set`.
  tenter gives a grant on a missing path no rule, so lym creates both directories (`mkdir -p`) before every tented start, gate tier commands included,
  or go inside the session cannot open its cache.
- `commondir` read-only entries with `missing: forbid`, since a main checkout has none.
- The `lym-state` grant replaced by read grants on each entry of `~/.local/state/lym` but `lym-credentials`.
- A `read_only` entry for `${bolt}/_tenter`, which tenter's standing approval requires of a standing-approved config directory.

A test checks that no grant of the shipped policy reaches lym's credential directory, so the launch guard's refusal is caught before a start.

No start guard is added for the autorun paths: under the shipped policy a guard refusing a start whose tent can write them would stop every tented start until the entries land (decision of agents-never-write-autorun-files, 2026-12-13).

Waits on tenter's tag `v0.4.0`; ten:orch mails it.
That is no entry of this board.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - codex-default-writable-roots-miss-agent-go-caches (class design, severity MEDIUM, open in rounds 1)
  - tenter-network-doc-keeps-env-names-policy-sets (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
