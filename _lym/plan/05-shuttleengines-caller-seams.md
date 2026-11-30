# Card 5 — shuttleengines-caller-seams

**Create:**
- `plan:internal/shuttleengines#ProviderSeams` -> `type ProviderSeams struct`
- `plan:internal/shuttleengines#NewForWorktreeWithSeams` -> `func NewForWorktreeWithSeams(cfg shuttleengine.Config, dirs configengine.Dirs, worktree shuttleengine.Worktree, seams ProviderSeams) (shuttleengine.EngineSet, error)`
- `plan:internal/shuttleengines#ProjectDir` -> `func ProjectDir(configDir, cwd string) string`
- `plan:internal/shuttleengines#HookStampTimeEnv` -> `func HookStampTimeEnv() string`
- `plan:internal/shuttleengines#ReplayHookCommands` -> `func ReplayHookCommands(settingsPath, event string, payload []byte) ([]string, error)`
- `plan:internal/shuttleengine/claudeengine#ProjectDir` -> `func ProjectDir(configDir, workdir string) string`
- `plan:internal/shuttleengine/claudeengine#ReplayHookCommands` -> `func ReplayHookCommands(settingsPath, event string, payload []byte) ([]string, error)`
- `plan:internal/shuttleengines#TestNewForWorktreeWithSeams` -> `func TestNewForWorktreeWithSeams(t *testing.T)`

**Edit:**
- `internal/shuttleengines#LaunchSeams`
- `internal/shuttleengines#registry`
- `internal/shuttleengines/doc.go`
- `internal/shuttleengine/claudeengine/doc.go`

**Extends:**
- `pattern/PATTERN-shuttle-provider-seam.md`

**Uses:**
- `internal/shuttleengines#build`
- `internal/shuttleengines#registeredConstructors`
- `internal/shuttleengines#NewWithSeams`
- `internal/shuttleengine/claudeengine#NewForWorktreeWithSeams`
- `internal/shuttleengine/claudeengine#StampTimeEnv`
- `internal/shuttleengine/claudeengine#projectDirUnder`

**Intent:** Give the Claude engine's seams their one route in, the entry point of `internal/shuttleengines` that takes caller seams and the worktree, as D3 decides, and expose what D2 and D4 need of the engine without a concrete import.

- `ProviderSeams` mirrors card 3's and card 4's `claudeengine.Seams` field for field, in engine-neutral words:
  `SessionID`, `LymPath`, `Home`, `ConfigDir`, `ProcessAlive`, `ProcessStart` and `CaptureDir`, each nil or empty keeping today's behaviour.
  `LaunchSeams` gains `Provider ProviderSeams`, and the registry's `claude` constructor builds its engine with `claudeengine.NewForWorktreeWithSeams`, mapping `seams.Provider` onto `claudeengine.Seams`.
  The zero `Provider` maps to the zero `Seams`, so `New`, `NewForWorktree`, `NewWithSeams`, `AccountKeeper` and the other builders keep today's engines; the Codex constructor ignores the field.
- `NewForWorktreeWithSeams` builds the set `NewForWorktree` builds with `LaunchSeams{Provider: seams}`, so a recorded launch is the one production sends but for the seams.
  Its doc names `internal/testkit/llmrec` as its one caller and says no production path calls it.
  `NewWithSeams`' doc keeps naming `lym shuttle manifest` and the parity test as its callers, which fill only the hook runner and sandbox probe.
- `ProjectDir` returns `claudeengine.ProjectDir`, the Claude engine's project-directory rule: `projectDirUnder(<configDir>/projects, workdir)`.
- `HookStampTimeEnv` returns `claudeengine.StampTimeEnv`.
- `ReplayHookCommands` returns `claudeengine.ReplayHookCommands`: every command the settings document at `settingsPath` declares for `event`, in entry order, leaving out creel's separate entries, which D2 keeps out of replay.
  A tool event's matcher filters nothing, per the parent's added entry that hook replay runs every declared command of an event:
  a replayed `PostToolUse` runs every `PostToolUse` command the document declares, whatever the payload's `tool_name`.
  The one matcher read is `SessionStart`'s, whose split entries the engine writes when a compaction context is set, `startup|resume|clear` and `compact`: such an entry matches when the payload's `source` is one of the names its matcher lists, so a replayed start records its event once, as the live start did.
  Creel's separate entries are a `PostToolUse` command that ends in creel's claim verb (`creelMailCommand`) and any entry Claude Code runs asynchronously to rewake the session, which is the idle waiter.
  The merged creel Stop command stays, since replay runs it whole.
  An event the document does not name returns no commands and no error; a file that cannot be read or decoded is an error naming the path.
- Both `doc.go` files gain a sentence: shuttleengines' names the entry point, the project-directory rule, the stamp-time name and the replay hook list; claudeengine's names `ProjectDir` and `ReplayHookCommands` as read through shuttleengines alone.
  `PATTERN-shuttle-provider-seam` holds: the concrete engine is still imported only by `internal/shuttleengines`, and `TestToldGeometryInvariant_AllowlistOnly`'s list needs no new import.
- `pattern/PATTERN-shuttle-provider-seam.md` gains a sentence beside its `NewWithSeams` bullet: `shuttleengines.NewForWorktreeWithSeams` is the one entry point that gives the Claude engine a caller's provider seams, and `internal/testkit/llmrec` its one caller.

`TestNewForWorktreeWithSeams` is `tier0` and builds a set with `dirs.Board` set under `t.TempDir()`, so the settings carry creel's hooks, and with every seam filled.
It pins the mapping from `ProviderSeams` onto the engine's seams field by field, which cards 3 and 4 do not, since they build the engine directly:
- the set's `claude` engine's `Prepare` launches under the `SessionID` source's id, exports the `ConfigDir` seam, names the `LymPath` seam in its python guard command, and carries one capture command per event naming the `CaptureDir` seam;
- its `ProcessLiveness` over a registry entry written under the `ConfigDir` seam answers from the `ProcessAlive` and `ProcessStart` seams;
- `ProjectDir("/c", "/w/a.b")` is `/c/projects/-w-a-b`, a value written from the rule's own encoding;
- `ReplayHookCommands` over that `Prepare`'s settings returns for `Stop` the merged creel Stop command and the capture command and no waiter;
  for `PostToolUse` with an `Edit` payload the edit-record command and no command ending in `lym creel hook-read claude`;
  over settings prepared with a non-empty compaction context, a `SessionStart` payload with `source` `startup` returns the recording command of the non-compaction entry alone, and one with `compact` returns that entry's recording command and the compaction command;
  for an event the document lacks nothing; for a missing file an error naming it; and for a file that does not decode an error naming it.
`HookStampTimeEnv` is a one-line read of `claudeengine.StampTimeEnv`, whose scrub card 4's `TestEnvScrub_MatchesTmuxkitServerEnviron` pins, so it takes no row here.
It adds about 0.3 seconds to one `tier0` run.

**ImpactSummary:** One new entry point and three read-only helpers in the registry package, one new field on `LaunchSeams` whose zero value keeps every existing builder's engines, and two new exports of the Claude engine read only through the registry.
