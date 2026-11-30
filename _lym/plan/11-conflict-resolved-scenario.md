# Card 11 — conflict-resolved-scenario

**Create:**
- `plan:internal/testkit/llmrec#ConflictResolved` -> `func ConflictResolved() Scenario`
- `internal/mergeresolve/conflictresolved_test.go`
- `internal/mergeresolve/conflictresolved_llm_test.go`
- `plan:internal/mergeresolve#TestConflictResolved_RecordsALiveSession` -> `func TestConflictResolved_RecordsALiveSession(t *testing.T)`

**Edit:**
- `internal/mergeresolve#TestMain`
- `internal/testkit/llmrec#Scenario`

**Uses:**
- `internal/mergeresolve#New`
- `internal/mergeresolve#Resolver.Resolve`
- `internal/testkit/llmrec#NewRecorder`
- `internal/testkit/llmrec#NewRecordingWorld`
- `internal/testkit/llmrec#NewWorld`
- `internal/testkit/llmrec#ReadRecording`
- `internal/testkit/llmrec#ApplyConfig`
- `internal/testkit/llmrec#DeriveBindings`
- `internal/testkit/llmrec#Recorder.SessionIDSource`
- `internal/testkit/llmrec#WriteDir`
- `internal/testkit/llmrec#Save`
- `internal/testkit/llmrec#Recorder.End`
- `internal/testkit/llmrec#Recorder.Check`
- `internal/shuttleengines#NewForWorktreeWithSeams`
- `internal/hubforge#NewHub`
- `internal/hubforge#AddPairWith`
- `internal/hubforge#OpenFabric`
- `internal/testkit/stencilkit#Seed`
- `internal/testkit/llmrec/doc.go`

**Intent:** Define the `conflict-resolved` scenario once in the kit and record it from a live session in `internal/mergeresolve`, the module that issues the session (D5, D6).

`Scenario` gains the conflict fixture's fields, and `ConflictResolved` returns the scenario:
the conflicted file's worktree-relative name and its base, ours and theirs contents, chosen so the merge conflicts on one hunk whose resolution is the only one open;
the conflict model-spec and the turn limit the recording runs under;
and its `ConfigSet`s, which keep the templates' `shuttle.edit_loop_edits` above 0 and `claude.batching_nudge.enabled` true, so the edit-record and batching hooks are installed as D2 states.

`conflictresolved_test.go` is a support file, `untagged`, holding the fixture both the recording and the replay tests build:
a `hubforge.NewHub` hub with a pair added by `hubforge.AddPairWith` under the slug the caller names, the scenario's config applied through `ApplyConfig`, the conflict made with gitkit commits of the scenario's ours and theirs on two branches, a real `fabricengine.Fabric` from `hubforge.OpenFabric`, and a `mergeresolve.Resolver` built by `New` over that Fabric, the shipped stencils from `stencilkit.Seed`, the scenario's model-spec, and a world's runner as its `Shuttle`.
For a recording world the `Shuttle` is a wrapper of the runner that passes `EngineName` and `Run` to it and calls `Recorder.End` as soon as `Run` returns, so the final snapshot comes before `Resolve` stages or concludes the merge.
It also builds the world's bindings from the hub's own values: its directories, reed's session name, shortname, slug, the strand names and guids reed's guid source mints, the world's session id and run id, config directory, home and `lym` path; `DeriveBindings` completes them with the project directory and the registry file name.
It names the git view and the committer the worlds take, each running git on the pair worktree through gitkit; the committer commits the given paths with the given message.
Every hubforge pair worktree carries fabric's `.lym` and `_lym` exclude, which the recorder's root comparison relies on: `AddPairWith` goes through `Topology.Add`, which calls `fabricengine.WireJunctionsWith`, the one writer of those entries.

`conflictresolved_llm_test.go` holds `TestConflictResolved_RecordsALiveSession`, a `tier3` test:
it takes the `claude` binary through `llmkit.Claude`, a tmux key through `tmuxkit.Socket` registered before the first reed boot, and a `lymbin` build;
it runs `Resolver.Resolve` over a recording world, which drives a real Claude session over real tmux, and asserts the outcome is resolved, the conflicted file holds no markers, and its report exists;
it asserts the session neither staged nor committed from the recording's effects, which hold no commit, and from `Check`, which refuses no index change, never from the worktree after `Resolve` concluded the merge;
it builds the recording with the readings the live run made, never `ReadRecording`'s: the outcome and turn-end readings from the run's result, the signal kinds from the engine's `ParseSessionSignals` over the live run's events file, the startup classification `Engine.Startup` gives each recorded `capture-pane` answer, through the engine `EngineSet.Lookup("claude")` returns from a set `shuttleengines.NewForWorktreeWithSeams` builds, and the transcript the live engine located;
it then asserts `ReadRecording` over the fresh recording equals those readings, and that the recording holds a `PostToolUse` hook of an `Edit` or `Write` call, so a take without one is recorded again;
it fills the source's Claude version from `llmkit.Claude`'s binary run with `--version`;
it then replays the fresh recording over a second hub under bindings that differ from the recording's in every placeholder, and compares outcome, turn-end readings, startup classifications and event kinds;
with `-llmrec.write` set it saves the recording, as `conflict-resolved.json` in `WriteDir()`, only once that replay passed;
a replay that fails names its unanswered calls and the config-directory files it read that the recording left out, with the way forward: add such a path to the kit's closed list, or fix the fixture or a binding, and record again.
Without `-llmrec.write` the test compares a live session with the stored recording; with none stored it fails naming the way forward, a run with `-llmrec.write`.
Its source names the command `lym gate test --tier 3 ./internal/mergeresolve -- -run TestConflictResolved_RecordsALiveSession -llmrec.write <kit testdata dir>`.
No gate runs `tier3`; the operator runs it, as card 12 asks.

`TestMain` calls `gitkit.HermeticGitEnv()` before `tmuxkit.Main`, since the package's tests now spawn git through gitkit and hubforge.

**ImpactSummary:** The package's test main turns hermetic for git and the kit's scenario type gains the conflict fixture's fields; no production code of either package changes.
