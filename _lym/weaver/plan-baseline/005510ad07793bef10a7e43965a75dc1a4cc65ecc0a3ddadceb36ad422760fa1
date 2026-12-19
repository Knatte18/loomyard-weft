# Card 7 — codex-agent-cache-root

**Edit:**
- `internal/shuttleengine/codexengine#Codex.readyHome` -> `func (c *Codex) readyHome(codex Config, confined bool) (home string, writableRoots []string, found checkout, err error)`
- `internal/shuttleengine/codexengine#Codex.Prepare`
- `internal/shuttleengine/codexengine#Codex.OpenLaunch`
- `internal/shuttleengine/codexengine/template.yaml`
- `internal/shuttleengine/codexengine/doc.go`
- `internal/shuttleengine/codexengine#TestLoadConfig_Template`
- `internal/shuttleengine/codexengine#TestPrepare_ExpandsHomeInWritableRoots`
- `docs/overview.md`

**Uses:**
- `internal/tenting#AgentCacheDir`
- `internal/shuttleengine#Runner.createGoCachesAhead`

**After:**
- `2-agent-cache-policy`

**Intent:**
A Codex session writes its own hub's agent cache, as a Claude session's tent does (D4, `PATTERN-engine-parity`).

- `readyHome` takes `confined`, the launch's `Spec.Confined` or `OpenSpec.Confined`, which the runner sets when the hub's tenting is on and the launch runs inside tenter.
  The record says "while the hub's tenting is on"; `confined` is narrower only for a spec that keeps its launch outside tenter (`specConfined`),
  whose session gets no tent settings and so writes no agent cache, so leaving the root out there loses nothing.
  When `confined` holds and the engine's `dirs.Board` names a hub, it appends `tenting.AgentCacheDir(c.dirs.Board, home)` to the writable roots, symlink-resolved like the others.
  The home is `os.UserHomeDir`, and the directory goes in only once it exists, as a configured root that does not exist is left out.
  The runner's `createGoCachesAhead` made it before Prepare.
  A home that cannot be found refuses the launch before anything is written, naming the error and the way forward: set `HOME`.
  `Prepare` passes `spec.Confined` and `OpenLaunch` passes `spec.Confined`.
  Its doc lists the root after the git dirs.
  Bound: the root names one hub's cache, so a Codex session writes no other hub's.
- `template.yaml`'s `codex.writable_roots` drops `~/.cache/lym-agent/go-build` and `~/.cache/lym-agent/go-mod` and keeps `~/.cache/go-build`.
  Its comment names the hub's agent cache among the roots lym adds itself.
  `grep -rln "lym-agent" --include=*_test.go internal cmd lymnet` finds the tests that pin the removed roots:
  `TestLoadConfig_Template` alone, beside `internal/tenting/agentpolicy_test.go`, which names tenter's `lym-agent` fixture and no root.
- `internal/shuttleengine/codexengine/doc.go`'s writable-roots sentence names the hub's agent cache for a confined launch.
- `docs/overview.md`'s Codex paragraph replaces the template's agent Go caches with the hub's agent cache that lym adds for a confined launch.

Tests, tier0:
- `TestLoadConfig_Template` wants `WritableRoots` `[~/.cache/go-build]`; its doc comment says so.
- `TestPrepare_ExpandsHomeInWritableRoots`, the one test of the package that sets `HOME`, keeps its Prepare and its want.
  It then sets `engine.dirs.Board` to `<base>/hub/_bolt` and calls `OpenLaunch` twice with `OpenSpec.Confined` set,
  since `OpenLaunch`'s line holds no hooks, developer instructions or creel delivery that a Board would change, so only the roots differ.
  The first call runs with the hub's cache absent and wants `codexCommand` of the sandbox mode, the lym home and the roots `repo.wantGitDirs(anchor)` then `cache`.
  The test then creates `filepath.Join(userHome, ".cache", "lym-agent", hash)`, spelled out in the test, where `hash` is `standalonestate.Hash8` of `<base>/hub`.
  The second call wants that directory appended after `cache`.
  Its `//testtiming:keep` reason gains the agent cache root, which it now pins too.
  This adds about 0.2 seconds to one `tier0` run.

**ImpactSummary:** `readyHome`'s two callers are `Prepare` and `OpenLaunch`, both on this card; an unconfined launch's roots are unchanged; the template loses two roots.
