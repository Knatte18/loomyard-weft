# Mirror tenter v0.4.0's lym-agent policy into the shipped agent policy

Three gaps let a confined agent session act outside its confinement, or kept it from starting at all:

- It could write the files an editor or direnv runs on open (`.vscode/tasks.json`, `.vscode/settings.json`, `.envrc`, `.idea/`) in its own worktree.
  Those files run when the operator opens or enters the worktree, before any landing.
- It shared the host's Go build and module caches with write access.
  It could therefore plant a cache entry or an extracted module that a host build, lym's production build included, then links.
- The `lym-state` grant let it read all of `~/.local/state/lym`, `lym-credentials` included.
  lym refuses every start whose tent can read that directory, so under the shipped policy no tented session started.

## What changes

- `go.mod` requires tenter `v0.4.0`.
  `internal/tenting/agentpolicy/grants.yaml` now parses to the same policy as tenter's `cli/testdata/lym-agent/grants.yaml` at that tag.
  The existing parity test, `TestAgentPolicy_MatchesTenterLymAgentTestData`, holds the two together.
  The policy now:
  - keeps `.vscode/tasks.json`, `.vscode/settings.json`, `.envrc` and `.idea` at the worktree root read-only under `missing: forbid`,
    so one present at the start stays as it is and a missing one cannot appear;
  - grants the sessions' own caches `~/.cache/lym-agent/go-build` and `~/.cache/lym-agent/go-mod`, in place of the host's.
    `env.set` points `GOCACHE` and `GOMODCACHE` at them,
    and `GOPROXY` reads the host's module download cache, read-only, before proxy.golang.org;
  - replaces the `lym-state` grant with read grants on each entry of `~/.local/state/lym` that sessions read, never `lym-credentials`;
  - makes `commondir`, and each git dir's `config`, `hooks`, `modules` and `worktrees`, read-only under `missing: forbid`, which covers a main checkout;
  - keeps `${bolt}/_tenter` read-only.
- tenter gives a grant on a missing path no rule, so go inside a session could not open a cache nobody had made.
  `tenting.ForAgent`, which every tented start goes through, gate tier commands included, now creates the directories `GOCACHE` and `GOMODCACHE` name in the policy's `env.set`.
  It expands them with tenter's own `ExpandEnvSet`, so `~/` means what it means to tenter.
  The grants-file section reader moves from `tenting.go` into `grantssections.go` beside it, and also reads `env.set`.
- Two new tests:
  - `autorunfiles` checks that the policy holds a `missing: forbid` read-only entry for every pattern of its list, so a new list entry fails until the policy covers it.
  - `tenting` checks that no grant reaches lym's credential directory: no grant may match it or a directory above it, or name a path beneath it.
- `docs/overview.md` describes the caches, the autorun entries and the per-entry state grants.

## Design decisions

- lym creates the caches the policy names, not fixed paths.
  The package's tests run with the operator's real `HOME`, so creating fixed paths on every start would write into it from every test that resolves a confinement.
  Reading `env.set` keeps the paths in one place, the policy, and fixtures that set no Go cache create nothing.
  `ForAgent` takes the home directory through a seam, and a `TestForAgent` row checks that only the two named caches get created under a test home.
- No start guard refuses a tent that can write the autorun paths.
  Under a policy without these entries, such a guard would stop every tented start.
  The read-only entries and the test against the autorun list cover the gap instead.
- Caches are created only for an absolute path, once expanded.
  go itself refuses a relative `GOCACHE`, so lym makes no directory relative to the start's working directory.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
