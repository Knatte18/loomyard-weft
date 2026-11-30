# Card 8 — llmrec-recorder

**Create:**
- `plan:internal/testkit/llmrec#Recorder` -> `type Recorder struct`
- `plan:internal/testkit/llmrec#RecorderOptions` -> `type RecorderOptions struct`
- `plan:internal/testkit/llmrec#NewRecorder` -> `func NewRecorder(opts RecorderOptions) *Recorder`
- `plan:internal/testkit/llmrec#Recorder.Outside` -> `func (r *Recorder) Outside(newGUID func() (string, error)) reedengine.Outside`
- `plan:internal/testkit/llmrec#Recorder.SessionIDSource` -> `func (r *Recorder) SessionIDSource() func() (string, error)`
- `plan:internal/testkit/llmrec#Recorder.Begin` -> `func (r *Recorder) Begin(sessionID string) error`
- `plan:internal/testkit/llmrec#Recorder.End` -> `func (r *Recorder) End() error`
- `plan:internal/testkit/llmrec#Recorder.Check` -> `func (r *Recorder) Check() error`
- `plan:internal/testkit/llmrec#Recorder.Recording` -> `func (r *Recorder) Recording(command string, source Source, bindings Bindings, startupTimeoutS int, readings Readings) (Recording, error)`
- `plan:internal/testkit/llmrec#GitView` -> `type GitView func(root string) (WorktreeView, error)`
- `plan:internal/testkit/llmrec#WorktreeView` -> `type WorktreeView struct`
- `plan:internal/testkit/llmrec#TestRecorder_Check` -> `func TestRecorder_Check(t *testing.T)`
- `plan:internal/testkit/llmrec#TestRecorder_Recording` -> `func TestRecorder_Recording(t *testing.T)`

**Uses:**
- `internal/testkit/tmuxrec#NewRecorder`
- `internal/testkit/tmuxrec#TmuxRun`
- `internal/testkit/tmuxrec#Recorder.Outside`
- `internal/testkit/tmuxrec#Recorder.RecordingFor`
- `internal/testkit/tmuxrec#Bindings.Placehold`
- `internal/testkit/llmrec#Recording`
- `internal/testkit/llmrec#Effect`
- `internal/testkit/llmrec#DeriveBindings`
- `internal/shuttleengines#ReplayHookCommands`

**Intent:** The recorder of D2 and D3: it takes one live session's tmux calls, effects and process reads into a `Recording`, and refuses one that holds what no kind expresses or a secret.

Taking the session:
- `RecorderOptions` names the tmux socket and the `tmuxrec.TmuxRun` the `tier3` test hands it (the kit spawns no tmux), the bound roots (the worktree, and the output files the session's spec names), the fence directory around them, the run-dir root the runner makes its run directories in, the config directory, the capture directory, the clock's `now`, the environment the secret scan reads, and the `GitView` the test hands it, since a kit runs no git.
- `NewRecorder` takes the run's start: every offset counts from the moment `NewRecorder` returns, which the `tier3` test makes just before `Resolver.Resolve`, so the launch's tmux calls take offsets too.
- `GitView` reads git's view of a worktree root into `WorktreeView`, a value of the kit's own: its tracked files and the untracked files git does not ignore with their content, its index as the `git ls-files --stage` listing (mode, object id, stage and path per entry), which exists for an unmerged index as for any other, the branch's HEAD commit, the HEAD tree as the same listing at stage 0, the HEAD commit's parent count, every ref and whether a merge is in progress.
  That view never holds the git directory, and it leaves out `.lym/` and the `_lym` junction through the `.git/info/exclude` entries fabric writes for a pair worktree.
- `Recorder.Outside` wraps a `tmuxrec.Recorder`'s outside.
  Each tmux call runs under the recorder's lock with its offset appended after it returns, so `Offsets` lines up with `tmuxrec`'s kept calls index for index, and a snapshot follows each call once `Begin` has run.
- `Recorder.SessionIDSource` is the session id source the recording world hands the engine's `SessionID` seam: it mints a fresh UUID v4 in the engine's shape and calls `Begin` with it before returning it.
  `Claude.Prepare` calls it after the runner made the run directory and before it writes any artifact, so `Begin` runs inside `Shuttle.Run`, before the launch's first tmux call.
- `Begin` takes the session id, finds the run directory as the one directory under the run-dir root that was not there at `NewRecorder`, takes the run id from its name for the run-id placeholder, snapshots the start state, and starts the watch of the capture directory through `internal/fswatch`.
  `Begin` on a recorder already begun fails, naming the second session id: recording a second session, as a second conflict attempt would start, is outside the kit, and the take is recorded again.
  A new `<n>-<event>.json` capture file there takes a snapshot, then becomes a hook effect carrying its event, its payload and its sequence number `n`, so hooks keep the order of their captures.
- A snapshot reads the worktree through `GitView`, the named output files, the config directory's session files and the fence.
  Each change since the last snapshot becomes an effect at that snapshot's offset, before the tmux call or captured hook that follows it: a changed or new file of the worktree's view or a named output file is a worktree write with its content then; a new single-parent commit on the branch is a commit with its message and paths; a changed file of the session's transcript directory (named by the session id), of the registry entry whose content names it, or of the kit's closed list of other paths, which starts empty, is a provider file.
  Every other file of the config directory is left out of the recording silently, whatever it names, so credentials, other sessions' files and the session's own files outside those paths never enter one and never block a save.
  A replay that reads a file left out fails the replay check the `tier3` test runs before a save, and the closed list grows by a change to the kit.
  Bound: writes between two snapshots collapse into the last content, and a file written and then restored between two snapshots leaves no effect.
  Bound: a write to a path git ignores, `.lym/` among them, outside the named output files is neither recorded nor refused.
- Each read of the process seam the recording world answers is kept as a `ProcessRead`.
- `End` takes the final snapshot and stops the watch.
  The recorder takes that snapshot when the session's run ends, never after the issuing module acts on the worktree, so a merge the module concludes after the run is never seen as the session's.
  `End` then marks each hook effect `Recorded` when one of the commands `shuttleengines.ReplayHookCommands` returns for its event and payload, over the run directory's `settings.json`, names the run directory's `events.jsonl`, so the recording knows which hooks the events file held.

Refusing (`Check`, which `Recording` runs first and which a test may run alone):
- a write outside the bound roots: a changed file under the fence that lies outside the worktree, the git directories and every path with a `.lym` or `_lym` segment, and is no named output file;
- a deletion from the worktree's view;
- an index change: an index listing at `End` that differs both from the listing at `Begin` and from the HEAD tree's listing, so neither a commit's own index update nor a merge index the session leaves as it found it refuses;
- a commit while a merge was in progress at `Begin`, and a commit with more than one parent;
- any other ref change: a ref added, removed or moved other than the branch's own advance by a single-parent commit;
- a provider file outside its bound (D3): a file the recording would take from the transcript directory, the registry entry or the closed list whose path, its links resolved, lies outside the config directory, such as a transcript directory entry that is a link out of it;
- a secret, per the parent's added entry: each string value of the config directory's `.credentials.json`, and the value of each account environment variable the engine reads, set in the environment `RecorderOptions` names: `CLAUDE_CONFIG_DIR` when it names no bound directory, each variable the hub's env module sets (`envconfig.LoadConfig(dirs).Vars`), and the closed list of Claude Code's account variables the kit names (`ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `CLAUDE_CODE_OAUTH_TOKEN`);
  each is matched raw and in its JSON-escaped form over every recorded byte: tmux answers, hook payloads, provider files and worktree writes.
Each refusal names the path, the change, or for a secret the kind and index of the call or effect it sits in, never the value.
Each also names the way forward the decision record gives: the scenario is recorded again, never edited, and a refusal that recurs on every take comes from the fixture, a missing binding or, for a provider file, the kit's closed list, which is fixed before recording again.

`Recording` then placeholds the calls through `tmuxrec.Recorder.RecordingFor` and every effect's paths, payload and content through `Bindings.Placehold` with the bindings the test hands it, completed by `DeriveBindings` and the run id `Begin` read, and stamps the source with the date and `runtime.GOOS`.

`TestRecorder_Check` is `tier0` in the kit's internal tests and drives `NewRecorder`, `Begin`, file writes under `t.TempDir()` trees, `End` and `Check`, with a `GitView` returning the kit's own `WorktreeView` values in sequence, an environment map in `RecorderOptions` rather than the process's, and no tmux call, so it runs in parallel.
Rows that refuse, each asserting the error names its path or change: a fence write outside the roots; a deletion; an index change; a commit while merging; a commit with two parents; a new ref; a transcript directory entry that links outside the config directory; a credentials value inside a worktree write raw; the same value JSON-escaped inside a hook payload; an env-module variable's value inside a tmux answer; `ANTHROPIC_API_KEY` set in the `RecorderOptions` environment with its value inside a tmux answer; `CLAUDE_CONFIG_DIR` naming a directory outside the bound ones with its value inside a hook payload; a credentials value inside a provider file; a second `Begin`, whose error names the second session id.
Each secret row also asserts that the error names the call or effect and not the value.
Rows that pass: a commit whose index update matches its HEAD tree; a merge index with unmerged entries the session leaves as it found it; a fence write under a `.lym` directory; a changed config-directory file of another session.

`TestRecorder_Recording` is `tier0` in the same tests and drives the same recorder over a `tmuxrec.TmuxRun` that answers each call with a fixed output, a value the code under test only passes on, with a fixed clock:
a capture file `1-Stop.json` written between two tmux calls becomes a hook effect with event `Stop`, sequence 1 and that payload, and the worktree write made before it becomes an effect whose `Hook` is 1;
with the run directory holding a `settings.json` the test writes, whose `Stop` command appends to the run directory's `events.jsonl` and whose `PostToolUse` command does not, the `Stop` effect is `Recorded` and a captured `PostToolUse` effect is not;
a worktree write made between two tmux calls takes the offset of the snapshot after the first and the index of the second as its `Call`;
a file written and restored between two snapshots leaves no effect;
a new single-parent commit the `GitView` sequence shows becomes a commit effect with its message and paths;
a changed transcript under the config directory's transcript directory becomes a provider-file effect, and a changed file elsewhere in the config directory becomes none;
and the recording's paths hold the placeholders the bindings name.
The two tests add about 0.5 seconds to one `tier0` run.
