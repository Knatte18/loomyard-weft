# Card 3 — claude-provider-seams

**Create:**
- `plan:internal/shuttleengine/claudeengine#Seams` -> `type Seams struct`
- `plan:internal/shuttleengine/claudeengine#NewForWorktreeWithSeams` -> `func NewForWorktreeWithSeams(cfg shuttleengine.Config, dirs configengine.Dirs, worktree shuttleengine.Worktree, seams Seams) *Claude`
- `plan:internal/shuttleengine/claudeengine#Claude.homeDir` -> `func (c *Claude) homeDir() (string, error)`
- `plan:internal/shuttleengine/claudeengine#Claude.loadConfig` -> `func (c *Claude) loadConfig() (Config, error)`
- `plan:internal/shuttleengine/claudeengine#loadConfigUnder` -> `func loadConfigUnder(dirs configengine.Dirs, home string) (Config, error)`
- `plan:internal/shuttleengine/claudeengine#Claude.mintSessionID` -> `func (c *Claude) mintSessionID() (string, error)`
- `plan:internal/shuttleengine/claudeengine#Claude.processReads` -> `func (c *Claude) processReads() (alive func(pid int) bool, startTime func(pid int) (string, bool))`
- `plan:internal/shuttleengine/claudeengine#TestNewForWorktreeWithSeams_ReachesEveryProviderRead` -> `func TestNewForWorktreeWithSeams_ReachesEveryProviderRead(t *testing.T)`

**Edit:**
- `internal/shuttleengine/claudeengine#Claude`
- `internal/shuttleengine/claudeengine#LoadConfig`
- `internal/shuttleengine/claudeengine#loadConfigOrRefuse` -> `func loadConfigOrRefuse(dirs configengine.Dirs, home string) (Config, error)`
- `internal/shuttleengine/claudeengine#Claude.Prepare`
- `internal/shuttleengine/claudeengine#Claude.OpenLaunch`
- `internal/shuttleengine/claudeengine#Claude.PromptCacheLifetime`
- `internal/shuttleengine/claudeengine#Claude.KeepWarmCaps`
- `internal/shuttleengine/claudeengine#Claude.PickAccount`
- `internal/shuttleengine/claudeengine#Claude.SwitchAccount`
- `internal/shuttleengine/claudeengine#Claude.ShowAccounts`
- `internal/shuttleengine/claudeengine#Claude.SetAccount`
- `internal/shuttleengine/claudeengine#Claude.RecordStatusLine`
- `internal/shuttleengine/claudeengine#UserSetupSource.UserSetup`
- `internal/shuttleengine/claudeengine#Claude.resolveLaunchAccount`
- `internal/shuttleengine/claudeengine#Claude.knownConfigDirs`
- `internal/shuttleengine/claudeengine#Claude.resolvedConfigDir`
- `internal/shuttleengine/claudeengine#Claude.resumeConfigDir`
- `internal/shuttleengine/claudeengine#Claude.sessionProjectDir`
- `internal/shuttleengine/claudeengine#registryHoldsLiveEntry` -> `func registryHoldsLiveEntry(registryDir, sessionID string, alive func(pid int) bool, startTime func(pid int) (string, bool)) bool`
- `internal/shuttleengine/claudeengine#Claude.ProcessLiveness`
- `internal/shuttleengine/claudeengine#Claude.CheckResume`
- `internal/shuttleengine/claudeengine#Claude.SessionHolder`
- `internal/shuttleengine/claudeengine/doc.go`

**Uses:**
- `internal/shuttleengine/claudeengine#claudeHomeDir`
- `internal/shuttleengine/claudeengine#newSessionID`
- `internal/shuttleengine/claudeengine#engineWithAnchor`
- `internal/shuttleengine/claudeengine#templateConfig`

**Intent:** Give the Claude engine the provider-facing seams of D3: its provider session id source, its provider home and config directory for every reader of them, and its reads of the provider process.
`Seams` is an exported struct whose zero value keeps today's behaviour; each field's doc says so:
- `SessionID func() (string, error)`: the id a fresh launch mints; nil mints with `newSessionID`.
- `Home string`: the provider home; empty reads `claudeHomeDir`.
- `ConfigDir string`: the config directory a launch runs under and every reader reads; empty resolves it as today.
- `ProcessAlive func(pid int) bool` and `ProcessStart func(pid int) (string, bool)`: the process liveness and start-time reads; nil reads `proc.IsAlive` and `proc.StartTime`.

`Claude` gains an unexported `seams Seams` field, and `NewForWorktreeWithSeams` returns the engine `NewForWorktree` returns with it set.
A `Claude` built by `New`, `NewFromConfig`, `NewForWorktree` or as a literal holds the zero `Seams`, so every existing caller and test keeps today's reads.
No production launch path calls `NewForWorktreeWithSeams`: card 5's `internal/shuttleengines` entry point is its one caller, and `llmrec` that entry point's one caller.

The readers go through the seams:
- `Claude.homeDir` returns `seams.Home` when set, else `claudeHomeDir()`.
  `Claude.resolveLaunchAccount` and `Claude.knownConfigDirs` take the home from it where they call `claudeHomeDir` today.
- `LoadConfig` becomes `loadConfigUnder(dirs, home)` with `claudeHomeDir`'s home, so its exported behaviour stays; `loadConfigUnder` is the body that validates `~/` account paths against the home it is given.
  `Claude.loadConfig` is `loadConfigUnder(c.dirs, home)` with `Claude.homeDir`'s home, and every `LoadConfig(c.dirs)` in a method of the engine calls it instead:
  `Claude.Prepare` (through `loadConfigOrRefuse`, which takes the home), `Claude.OpenLaunch`, `Claude.PromptCacheLifetime`, `Claude.KeepWarmCaps`, the account verbs `Claude.PickAccount`, `Claude.SwitchAccount`, `Claude.ShowAccounts`, `Claude.SetAccount` and `Claude.RecordStatusLine`, `Claude.knownConfigDirs`, `Claude.resolvedConfigDir` and `Claude.resumeConfigDir`.
  The search `grep -n "LoadConfig(\|loadConfigOrRefuse(\|claudeHomeDir()" internal/shuttleengine/claudeengine/*.go` found them.
  `UserSetupSource.UserSetup` also calls `loadConfigOrRefuse`; it serves the Codex engine's user setup, holds no `Claude`, and passes `claudeHomeDir`'s home, so its behaviour stays.
  `claudeConfigDir`'s one caller, `UserSetupSource.resolveConfigDir`, serves the same user setup and is left out.
- With `seams.ConfigDir` set, `Claude.resolveLaunchAccount` ignores accounts and the env module:
  it returns the export of that directory (`accountEnv{dir: ConfigDir}`) and `launchedAccount{ConfigDir: ConfigDir}`, so the launch line exports `CLAUDE_CONFIG_DIR` as that directory and `account.json` names it;
  `Claude.knownConfigDirs` returns that directory alone, so the transcript, registry and resume readers read it and nothing of the host.
- `Claude.mintSessionID` returns `seams.SessionID()` when set, else `newSessionID()`; `Claude.Prepare` and `Claude.OpenLaunch` mint through it.
  A source that fails makes `Prepare` return `mint session id: <its error>` before any artifact is written, as a failed `newSessionID` does.
  A resumed launch still validates and uses `spec.ResumeSessionID` and calls no source.
- `Claude.processReads` returns the seams' reads, each nil one replaced by `proc.IsAlive` or `proc.StartTime`.
  `Claude.ProcessLiveness`, `Claude.CheckResume` and `Claude.SessionHolder` pass them where they pass `proc.IsAlive, proc.StartTime` today.
  `registryHoldsLiveEntry` takes the two reads, and its one caller `Claude.sessionProjectDir` passes `Claude.processReads`'s.

`doc.go` gains a paragraph naming the seams, their zero value as today's behaviour, and `internal/shuttleengines` as the only route a caller fills them through.

`TestNewForWorktreeWithSeams_ReachesEveryProviderRead` is `tier0` in the package's internal tests and builds the engine with `NewForWorktreeWithSeams` over `engineWithAnchor`'s anchor and `templateConfig`, with `Home` and `ConfigDir` under `t.TempDir()`.
It never writes under the process's `HOME` and sets no environment variable, so it runs in parallel.
Its rows:
- with `Home` set and `ConfigDir` empty, `Prepare`'s `account.json` names `<Home>/.claude`, and a transcript written under `<Home>/.claude/projects/<the encoded cwd>/` is the session `LocateSessions` returns, so the home seam reaches the account resolution and the transcript reader;
- a source returning `"11111111-1111-4111-8111-111111111111"` makes `Prepare`'s launch carry that session id, its launch line export `CLAUDE_CONFIG_DIR` as the seam's directory, and `account.json` name that directory;
- a source returning an error fails `Prepare` naming it, and the run directory holds no `settings.json`;
- a registry entry written under `<ConfigDir>/sessions/` naming pid 7 and the session id reads `LivenessAlive` from `ProcessLiveness` when the alive and start-time reads answer true and the entry's start time, and `LivenessDead` when the alive read answers false;
- a transcript written under `<ConfigDir>/projects/<the cwd encoded by projectDirUnder>/` is the one session `LocateSessions` returns for that cwd, while one written under `<Home>/.claude/projects/` is not, so a set config directory leaves out the home default.
The registry entry and transcript are the engine's own read formats, built in its own tests.
It adds about 0.3 seconds to one `tier0` run.

**ImpactSummary:** One new exported type and constructor; 16 methods, the Codex user setup's config load and two helpers of the package read through the seams, whose zero value keeps every current caller's behaviour; `LoadConfig`'s signature and behaviour are unchanged.
