# Card 2 — agent-cache-policy

**Create:**
- `plan:internal/lymdirs#AgentCacheDirName` -> `const AgentCacheDirName = "lym-agent"`
- `plan:internal/lymdirs#AgentCacheRoot` -> `func AgentCacheRoot(home string) string`
- `plan:internal/tenting#PlaceholderAgentCache` -> `const PlaceholderAgentCache = "agent_cache"`
- `plan:internal/tenting#ErrNeedsOperator` -> `var ErrNeedsOperator = errors.New("the start waits on the operator")`
- `plan:internal/tenting#AgentCacheDir` -> `func AgentCacheDir(boltDir, home string) (string, error)`
- `plan:internal/tenting#CreateAgentCache` -> `func CreateAgentCache(boltDir string, home func() (string, error)) error`
- `plan:internal/tenting#ensureBeneath` -> `func ensureBeneath(root, dir string) error`
- `plan:internal/shuttleengine#tenterSeams.userHome` -> `func (s tenterSeams) userHome() (string, error)`
- `plan:internal/shuttleengine#agentCacheOf` -> `func agentCacheOf(t *testing.T, home string) string`

**Edit:**
- `go.mod`
- `go.sum`
- `internal/tenting/agentpolicy/grants.yaml`
- `internal/lymdirs/doc.go`
- `internal/tenting#ForAgent` -> `func ForAgent(tenterPath, boltDir, worktreeRoot, recordsRoot, sessionOwner string, account func() (Account, error), home func() (string, error)) (Confinement, error)`
- `internal/tenting#forAgent`
- `internal/tenting#grantsSections`
- `internal/tenting#readGrantsSections`
- `internal/shuttleengine#AgentConfinement` -> `func AgentConfinement(tenterPath, boltDir, worktreeRoot, recordsRoot, sessionOwner string, account func() (tenting.Account, error), home func() (string, error)) (tenting.Confinement, error)`
- `internal/shuttleengine#tentConfinement` -> `func tentConfinement(tenterPath string, cfg Config, worktreeRoot, sessionOwner string, reader TentAccountReader, resolve func() (TentAccount, error), path tentPath, home func() (string, error)) (tenting.Confinement, error)`
- `internal/shuttleengine#tenterSeams`
- `internal/shuttleengine#codeRunConfinement`
- `internal/shuttleengine#reviveLine`
- `internal/shuttleengine#Runner.checkTenterStart`
- `internal/shuttleengine#Runner.createGoCachesAhead`
- `internal/shuttleengine/doc.go`
- `internal/claudecli#operatorLaunchInTenter`
- `internal/tenting_test#TestForAgent`
- `internal/tenting_test#TestForAgent_FillsTheGitShimDir`
- `internal/tenting#ForAgentUnder`
- `internal/shuttleengine#quietTentSockets`
- `internal/shuttleengine#TestRunner_StartsSessionsInTenter`
- `internal/shuttleengine#TestCodeRunConfinement`
- `internal/shuttleengine#TestRevivalLine`
- `internal/shuttleengine#TestTentAccount`
- `internal/shuttleengine#boltDeclaringRecords`
- `internal/claudecli#TestOperatorLaunchInTenter`
- `internal/creelcli#brokerHub.confined`
- `internal/creelcli#brokerHub.fittedAgentPolicy`
- `internal/creelcli#brokerHub.approveTenter`
- `internal/tenting_test#confineTaskStart`
- `internal/tenting_test#TestAgentPolicy_ATaskSessionReadsTheHubAndWritesNoOtherWorktree`
- `internal/tenting_test#TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfEitherStore`
- `internal/tenting_test#TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount`
- `internal/tenting_test#TestAgentPolicy_ATaskSessionRunsTheRmWrapperClaudeCodeWrites`
- `internal/tenting_test#TestAgentPolicy_ABashOnASocketReadsNoStartupFileOfTheUser`
- `docs/overview.md`
- `pattern/PATTERN-sole-parsers.md`

**Delete:**
- `internal/tenting#CreateGoCaches`
- `internal/tenting#createGoCaches`
- `internal/tenting#goBuildCacheEnv`
- `internal/tenting#goModuleCacheEnv`
- `internal/tenting_test#skipUnenforced`

**Uses:**
- `internal/claudecli/doc.go`
- `internal/tenting#Confinement.OutdatedAgentPolicyWayForward`
- `internal/tenting#Confinement.ApproveLine`
- `internal/tenting_test#TestAgentPolicy_MatchesTenterLymAgentTestData`
- `internal/shuttleengine#boltWithPolicy`

**After:**
- `1-langtable-tent-block`

**Intent:**
Bump lym to tenter v0.16.0, take that release's lym-agent fixture into the shipped policy, and give every tented start of a hub one agent cache (D1, D4, D7, D8, D10, D11, D13).
The overview's Shared Decisions name the release and the decision record's entry that picks it.
`AgentCacheDir`, `CreateAgentCache`, `ensureBeneath` and `ErrNeedsOperator` go in a new file `internal/tenting/agentcache.go` with a file header,
since `tenting.go` is near the file-length cap.

The bump and the policy:
- `go.mod` requires `github.com/Knatte18/tenter v0.16.0` and `go.sum` takes its lines, through `go get github.com/Knatte18/tenter@v0.16.0`.
- `internal/tenting/agentpolicy/grants.yaml` takes every key and value of `cli/testdata/lym-agent/grants.yaml` at v0.16.0, which `go list -m -f '{{.Dir}}' github.com/Knatte18/tenter` locates once the module is downloaded.
  This adds `required: true`, the `agent_cache` placeholder and the `agent-cache` grant in place of `agent-go-build-cache` and `agent-go-module-cache`.
  It adds the `etc` grant's `except` list, the `uv-python`, `fnm-node`, `rustup` and `cargo-bin` exec grants, and the private places' `size`.
  It drops `GOCACHE` and `GOMODCACHE` from `env.set` and drops the `gitconfig` and `git-user-config` grants.
  It raises the untrusted route's `session_bytes` from 16384 to 1048576, with the fixture's comment on the parallel NuGet tunnels it leaves room for.
  The fixture is taken whole, so every other budget stays as it is (D9 as the decision record's v0.16.0 entry amends it).
  The file keeps lym's own header lines: the operator copies it into `_tenter/` and approves it, and a test pins it to tenter's fixture.
  It takes the fixture's comments on what changed, so its header names what a session can plant in `${agent_cache}`.
  `TestAgentPolicy_MatchesTenterLymAgentTestData` then holds both copies equal, `network.local_tcp: allow` included, with no change to the test.
  The `claude-rm-guard` grant's four lines and the line `  local_tcp: allow` stay byte for byte as the fixture writes them at v0.16.0,
  since `TestAgentPolicyLag` edits the shipped text at those spans and stays unchanged.
  `internal/sandboxhub/judge_test.go` reads the shipped `env.keep`, which v0.16.0 leaves as it is.
  `internal/autorunfiles/agentpolicy_test.go` reads its `read_only` entries, also unchanged,
  and `internal/tenternetdoc/tenternetdoc_test.go` reads `docs/tenter-network.md` alone, so all three stay valid unchanged.
  `internal/tenting/hostgitpolicy/grants.yaml` keeps its own git config grants, since D8 names the agent policy's two copies alone.

The cache's path:
- `lymdirs.AgentCacheDirName` names the directory `lym-agent`.
  `AgentCacheRoot(home)` answers `<home>/.cache/lym-agent`.
  `internal/lymdirs/doc.go` names that root among the directories lymdirs places outside the state directory.
- `tenting.AgentCacheDir(boltDir, home)` answers `AgentCacheRoot(home)` joined with `standalonestate.Hash8` of the hub directory, `filepath.Dir(boltDir)`.
  So two hubs get two directories, and every start of one hub, Codex's included, finds the same one.

The start's resolution, `forAgent`:
- `grantsSections` gains `found`, false when the config directory holds no grants file, and `readGrantsSections` sets it.
- A found policy that does not declare `PlaceholderAgentCache` is refused before any placeholder is filled (D13).
  The refusal names the grants file and says the policy is older than the shipped one, which declares `agent_cache`.
  Its way forward is `OutdatedAgentPolicyWayForward`, done once every machine that runs the hub has the deploy, and then the approval on each of those machines.
  The error matches `ErrNeedsOperator`, which marks a refusal that only the operator clears, so a later card can halt the run on it.
  The input that reaches it is any hub whose `_tenter/grants.yaml` was approved from the policy lym shipped before this card.
  A missing grants file declares nothing and is not refused: tenter refuses that start itself.
- A declared `agent_cache` takes `AgentCacheDir(boltDir, home)`.
  `ensureBeneath(root, dir)` first creates `AgentCacheRoot(home)` with `os.MkdirAll`.
  It then walks each component of `dir` beneath that root with `os.Lstat`, following no link, and creates each missing one with `os.Mkdir` at mode 0o755.
  A `dir` that is not beneath the root is a wiring defect: it panics, naming the `dir` and the root.
  No input reaches that panic, since `AgentCacheDir` lies beneath the root, and card 1's parse keeps every tent value beneath the cache.
  It refuses a component that is a link or no directory, before it creates anything beneath it.
  A link above the root, such as a linked `/home`, is not checked (D4).
  Its refusal names the link or the component and says: remove it from a host shell, since a re-approval does not clear it.
  It matches `ErrNeedsOperator` too.
  No session can make the per-hub directory a link: the grant binds that directory itself, and no grant writes its parent, the root.
  So the input at the per-hub directory is a link a host process made there.
  The input a session can make is a link at a tent setting's directory beneath it, such as `{agent_cache}/go-build`, which card 4's resolution checks through the same `ensureBeneath`.
- `createGoCaches` and its call go; `ForAgent` takes `home`, nil meaning `os.UserHomeDir`, and hands it to `forAgent`.
- The doc comments of `ForAgent` and `forAgent` and the tenting package comment in `tenting.go` replace their Go-cache sentences with the agent cache, the D13 refusal and the link refusal.
  So do the opening comment of `internal/tenting/grantssections.go` and the file comment of `internal/tenting/export_test.go`, which holds `ForAgentUnder`.

The early creation and the callers:
- `CreateAgentCache(boltDir, home)` replaces `CreateGoCaches`.
  It reads the hub's grants file and, when the file declares `agent_cache`, makes the per-hub directory through `ensureBeneath`.
  An empty `boltDir` creates nothing.
  It returns `ensureBeneath`'s error unchanged, so its caller can skip the creation on a failed check.
- `Runner.createGoCachesAhead` keeps its name and calls `tenting.CreateAgentCache(r.cfg.BoltDir, r.tenter.userHome)`.
  It logs a failure at Warn and leaves the refusal to the start's resolution, as today.
  Its doc says it makes the hub's agent cache, so the cache exists before an engine's Prepare lists writable roots.
- `tenterSeams` gains the field `home func() (string, error)`, nil meaning `os.UserHomeDir`, and `userHome` answers through it.
- `AgentConfinement` takes `home` and passes it to `tenting.ForAgent`.
  `tentConfinement` takes `home` and passes it on.
  `codeRunConfinement`, `reviveLine` and `Runner.checkTenterStart` pass their seams' `userHome`.
  `operatorLaunchInTenter` and `brokerHub.confined` pass nil.
- `internal/shuttleengine/doc.go`'s list of the placeholders passed by `--set` gains `agent_cache`, the hub's agent cache,
  and its sentences on the directories created before a start gain the agent cache.
- `pattern/PATTERN-sole-parsers.md`'s grants-file entry names `CreateAgentCache` beside `ForAgent`.
- `docs/overview.md`'s sentences on `GOCACHE`, `GOMODCACHE` and `~/.cache/lym-agent`, in the tenting paragraph, are replaced.
  The new text says lym fills `${agent_cache}` with one directory per hub under `~/.cache/lym-agent/` and creates it before each start.
  It says a policy without that placeholder, or a cache directory that is a link, is refused until the operator acts.
  It says the policy sets `required: true`, `except` on `/etc` and sizes on the private places.
  The package tree's `internal/tenting/` entry names the creation of the hub's agent cache in place of the Go caches.

Tests:
- `TestForAgent` (tier0):
  - Every row whose grants file is staged declares `agent_cache: {kind: dir}` among its placeholders.
    Rows with no placeholders section gain one.
    The rows `OutsideAHubLeavesTenterItsOwnConfig`, `NoGrantsFileSetsNoPlaceholder` and the new D13 row are the exceptions.
    Those rows' `wantValues` gain `agent_cache` through a stand `"agent_cache"`.
    The stand resolves to `filepath.Join(home, ".cache", "lym-agent", hash)`, spelled out in the test,
    where `hash` is `standalonestate.Hash8` of the row's own hub directory, the one `boltWith` returns.
    `wantHomeDirs` of those rows hold `.cache`, `.cache/lym-agent` and `.cache/lym-agent/<hash>`.
  - The row `CreatesTheGoCachesTheEnvNames` is replaced by `FillsAndCreatesTheHubsAgentCache`.
    That row asserts the value equals the stand above and that the directory exists.
    It also asserts that a start of a second hub under the same home fills that hub's own stand, another directory.
  - A row `AnAgentCacheThatIsALinkIsRefused` gains a `setup func(t *testing.T, hub, home string)` column, run before the row's one `ForAgentUnder` call.
    Its setup creates `<home>/.cache/lym-agent` and makes `<home>/.cache/lym-agent/<hash>` a link to a fresh directory, as a host process could.
    It asserts an error matching `tenting.ErrNeedsOperator` that names the link and `host shell`, and that nothing was created at the link's target.
  - A row `APolicyWithoutTheAgentCacheFailsAsAnOlderPolicy` sits beside `AnAccountDirWithoutTheLoginFileFailsAsAnOlderPolicy`.
    Its grants are `placeholders:\n  worktree: {kind: dir}\n`.
    It asserts an error matching `ErrNeedsOperator` whose text names the grants file and `lym tenter approve`.
  - Rows that assert error text gain a `wantErrText []string` and a `wantOperator bool` column; the other error rows keep `wantErr` alone.
- `TestForAgent_FillsTheGitShimDir` (tier0): its grants file declares `agent_cache` beside `git_shim_dir`; every check stays as it is.
- `quietTentSockets` fills a nil `home` with a fresh `t.TempDir()`, so no shuttleengine test writes the user's real home.
  Its doc comment says so.
- `agentCacheOf(t, home)` answers the one directory under `<home>/.cache/lym-agent`, failing `t` when there is not exactly one.
  It serves the line words of the shuttleengine tests alone, whose hub paths their fixtures make; `TestForAgent` pins the per-hub name itself.
- `TestRunner_StartsSessionsInTenter`, `TestCodeRunConfinement`, `TestRevivalLine` and `TestTentAccount` (tier0):
  - Every policy they stage for a start that resolves declares `agent_cache`.
    That covers `boltDeclaringRecords`, the inline hub and `git_check` policies, `boltWithNoHostGitPolicy`'s `grants: {}` in the no-host-git rows, and `TestTentAccount`'s `declares` and `grants: {}`.
  - Every expected line that names a Bolt policy's placeholders gains `--set 'agent_cache=<dir>'` in name order.
    The dir is `agentCacheOf` of the start's seams home: the fixture runner's `tenter.home`, or the row's own seams.
  - Every other check of each test still holds: only the staged policy text and the placeholder words change.
- `TestOperatorLaunchInTenter` (tier1) sets `HOME` to a fresh temp directory before it starts, since the test is not parallel and the start now creates the agent cache under the home.
  Its staged policy declares `agent_cache` beside `records`.
- `brokerHub.fittedAgentPolicy` (tier2) matches the shipped private `/tmp` as `  tmp: {access: [read, write, exec, connect], size: 8GiB}\n`.
  It replaces it with the same line without `connect`, since the shipped line now carries the size.
- The hub tests of `internal/tenting/agentpolicy_hub_linux_test.go` (tier1): `confineTaskStart` approves the shipped policy, and `ForAgentUnder` fills and creates the cache under the test's home.
  Under `required: true` tenter refuses every start on a machine that lacks a layer.
  So `confineTaskStart`, after its `ForAgentUnder` call, makes one `confinement.CheckLine(worktree, "true")`.
  It calls `t.Skipf` when the error matches `tenting.ErrRefused` and holds `the grants file sets required: true, and a layer is missing`.
  `skipUnenforced`, which skips a start that goes on without a layer, can no longer fire, so it and its calls go.
- `brokerHub.approveTenter` (tier2) skips when `tenter approve` shows any layer as missing, not `landlock` alone,
  since a start under the shipped policy now refuses on each of them.

The changed tier0 tests add about 0.5 seconds to one `tier0` run.

**ImpactSummary:** Re-signs `ForAgent`, `AgentConfinement` and `tentConfinement`, whose callers are `AgentConfinement`, `tentConfinement`'s three callers, `operatorLaunchInTenter` and `brokerHub.confined`, all on this card. It replaces `CreateGoCaches`, whose one caller is `Runner.createGoCachesAhead`, and rewrites the shipped policy. Every test that stages a tented start's policy changes its text.
