# Mirror tenter v0.4.0's lym-agent policy into the shipped agent policy

The shipped policy for tented sessions had three faults:

- A session could write the files an editor or direnv runs on open
  (`.vscode/tasks.json`, `.vscode/settings.json`, `.envrc`, `.idea/`) in its own worktree.
  Those files run when the operator opens or enters the worktree, before any landing.
- A session shared the host's Go build and module caches with write access.
  It could plant a cache entry or an extracted module that a host build, lym's production build included, then links.
- The `lym-state` grant read all of `~/.local/state/lym`, `lym-credentials` included.
  lym refuses every start whose tent can read that directory, so under the shipped policy no tented session started.

## What changes

- `go.mod` requires tenter `v0.4.0`.
  `internal/tenting/agentpolicy/grants.yaml` follows tenter's `cli/testdata/lym-agent/grants.yaml` at that tag,
  as `TestAgentPolicy_MatchesTenterLymAgentTestData` requires.
  The policy now:
  - keeps the four autorun paths at the worktree root read-only under `missing: forbid`,
    so one present at the start stays as it is and a missing one cannot appear;
  - grants `~/.cache/lym-agent/go-build` and `~/.cache/lym-agent/go-mod` in place of the host's Go caches.
    `env.set` points `GOCACHE` and `GOMODCACHE` at them,
    and `GOPROXY` reads the host's module download cache, read-only, before proxy.golang.org;
  - replaces the `lym-state` grant with read grants on each entry of `~/.local/state/lym` that sessions read,
    never `lym-credentials`;
  - makes `commondir`, and each git dir's `config`, `hooks`, `modules` and `worktrees`, read-only
    under `missing: forbid`, which covers a main checkout;
  - keeps `${bolt}/_tenter` read-only.
- lym creates the directories that `GOCACHE` and `GOMODCACHE` name in the policy's `env.set`,
  since tenter gives a grant on a missing path no rule.
  `tenting.ForAgent`, which every tented start goes through, does this.
  While `shuttle.tenting` is on, shuttle also does it before an engine prepares a new, opened or resumed session,
  because Codex leaves out a writable root that does not exist.
- Codex's default `writable_roots` adds the two new caches.
  It keeps `~/.cache/go-build`, which an untented `workspace-write` session builds with.
- `docs/tenter-network.md` no longer keeps `GOCACHE` or `GOMODCACHE` in its `env` block,
  because tenter refuses a name that is both kept and set.
- New tests check that the policy has a read-only entry for every pattern in `internal/autorunfiles`,
  and that no grant written under `~/` reaches lym's credential directory.
- `docs/overview.md` describes the cache creation, the autorun entries, the per-entry state grants
  and Codex's writable roots.

## Design decisions

- The caches to create are read from the policy's `env.set`, not fixed in code.
  A test fixture that sets no Go cache so creates nothing under the developer's home.
  Codex's default `writable_roots` names the two paths separately, so a change of them in the policy needs one there too.
  `~/` is expanded with tenter's `ExpandEnvSet`, and a value that is still relative is left for go to refuse.
- No start guard refuses a tent that can write the autorun paths.
  Under a policy without the new entries, such a guard would stop every tented start.
- The autorun entries cover the worktree root only.
  The `internal/autorunfiles` patterns match at any depth, so a nested `.envrc` stays writable.
- Sessions share the caches under `~/.cache/lym-agent` with each other,
  so one session can still plant an entry that a later session's build links.
- In a linked worktree, a session can neither initialise a submodule nor commit in an initialised one.
- The host build cache trim does not reach the new caches.

## To check by hand

- A hub reads its own `_tenter/grants.yaml`, which lym never writes.
  Copy the new policy there, keeping the hub's own additions, then commit it and run `lym tenter approve`.
- Codex's default `writable_roots` and the agent Go caches, in `internal/shuttleengine/codexengine/template.yaml`:
  check that go builds in a tented `workspace-write` Codex session, including the first one on a machine without the caches.
  No test covers creating the caches before the engine prepares the launch.
  A hub whose `codex.yaml` already sets `writable_roots` should be checked for the two new entries.
- `env` names that the policy sets and the network page kept, in `docs/tenter-network.md`:
  check that a start accepts the page's `env` block merged into the shipped policy.
  A hub that merged the old block needs `GOCACHE` and `GOMODCACHE` removed from `env.keep`.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
