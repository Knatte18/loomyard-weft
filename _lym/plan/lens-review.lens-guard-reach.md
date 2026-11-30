```yaml
lens: guard-reach
outcome: reported
```

Lens guard-reach: whether each guard, refusal, branch and test row the cards add can be reached from a real entry point.

**BLOCKING — Card 8 (`Recorder.Begin`) and Cards 9 and 11: no caller can reach `Begin`, so the recorder's states never occur.**
- `Begin(sessionID)` runs "once the runner knows" the session id. It snapshots the start state, starts the capture watch and fixes the base that every offset counts from.
- Card 11's tier3 test reaches the session only through `Resolver.Resolve`. Resolve calls `r.deps.Shuttle.Run(spec)` synchronously for the whole session (internal/mergeresolve/mergeresolve.go:101), and the session id is minted inside that `Run`, in `Claude.Prepare`.
- No card says who calls `Begin` mid-`Run`. Card 9's recording world fills only home, config dir and capture dir; it does not wrap the session-id seam or any runner hook to call `Begin`.
- So the offset base for tmux calls made before `Begin` is undefined, and `Begin`'s snapshot and capture watch never run.
- The bound on provider files keyed to the session id, and every snapshot effect, are unreachable in the real recording.
- Card 8 also never says how the recorder learns the run directory, though it reads the run id from that directory's name.

**MEDIUM — Card 8, the index-change refusal: the index tree is undefined during a conflict.**
- The rule compares the index tree at `End` with the one at `Begin` and with the HEAD tree.
- In `conflict-resolved`, `Begin` falls mid-merge with unmerged index entries. Card 8 says only that `GitView` reads "its index tree", and `git write-tree` fails on an unmerged index.
- The case D2 explicitly admits, a merge index the session leaves as it found it, therefore has no defined value.
- The tier0 rows pass only because the fake `GitView` hands back values. The real git view of Card 11 errors at `Begin`, or fakes the comparison.
- The card should name an index state that exists for an unmerged index, such as the `ls-files --stage` listing.

**MEDIUM — Card 5 (`ReplayHookCommands`) and Card 9: replay runs every command for an event and ignores each entry's matcher.**
- In the settings, PostToolUse entries carry matchers: the edit-record hook's `Edit|Write` (editrecord.go:21) and the batching nudge's tool matcher. PreToolUse entries carry matchers too (settings.go:570).
- `ReplayHookCommands(settingsPath, event)` returns commands per event, and Card 9 runs them all for each captured hook.
- So a replayed PostToolUse of, say, a Read call runs the batching-nudge verb, and each PreToolUse runs every guard. Claude Code applies the matcher and would have run neither.
- The batching-nudge state and output then differ from the recorded session. No card filters by the matcher against the payload's `tool_name`.

**MEDIUM — Card 12 `ReachesAnEffectBetweenCallsBeforeTheNextCall`: the row cannot tell the clock branch apart.**
- Card 9 fires an effect when the replay passes the call it preceded, or when the clock reaches its offset, whichever comes first.
- The row asserts only that the Stop record is in the events file when `OnCall` runs for the next tmux call.
- A world that fires effects only on passing calls meets that, so the clock-reaches-offset branch, the one D4's criterion is about, is never reached.
- To discriminate, the row must observe the effect where no later tmux call can deliver it: the wait loop reading it while the replay is still short of that call.

**MEDIUM — Card 12 `EndsWhenOutOfAnswers`: the out-of-answers state does not arise as the row describes it.**
- The row cuts the recording's calls after launch but keeps its effects.
- The wait loop's repeated `capture-pane` reads are answered again from the latest recorded answer (tmuxrec.go:397-404), and each `Sleep` advances the replay clock.
- As the clock passes the later effects' offsets they fire: the worktree write that removes the markers, the report, the Stop hook. The run can then end done and Resolve return resolved, not stuck.
- If the cut instead falls before the prompt send, the next change call is unanswered and the row repeats `FailsACallTheRecordingCannotAnswer`.
- Either way, "out of answers, ends through the deadline" is not reached.

**MEDIUM — Card 12 `FailsACallTheRecordingCannotAnswer`: the expected "stuck" result is unreachable when the cut call falls inside `Start`.**
- When `Shuttle.Run` returns an error, `resolveConflicts` returns `(Result{}, err)` and does not abort the merge (mergeresolve.go:101-106).
- An unanswered change call "after the launch" that is still inside `Runner.Start` (registering the strand, sending the deferred prompt) is a `Run` error. Resolve then returns that error, not stuck.
- Only a failure the wait loop classifies as not done reaches `abortAndStuck`.
- The row must name a cut call past `Start`, or assert the error and the merge left in progress.

**LOW — Card 12 `RunsTheWorldsLym`: `t.Setenv` panics under a parallel parent.**
- The row says it is not parallel, but Go's `t.Setenv` also panics when any ancestor called `t.Parallel`.
- The card does not say `TestConflictResolved_Replays` itself stays serial.

**LOW — Card 8, the bound on provider files: the refusal fires on every real take.**
- Anything changed under the config directory that names the session id outside its transcript directory and registry entry refuses, and the closed list starts empty.
- In a real session, files Claude Code writes beside the transcript that carry the id (its todo and history files, for example) would meet that rule on every take.
- The guard is reached by real state every time, so no recording can be saved until the list grows. No card plans that growth.

**LOW — Card 9, process reads: an earlier read has no stated answer.**
- Process reads are answered from the `ProcessRead`s at or before the clock's time.
- A liveness read before the first recorded `ProcessRead` (an early `checkLivenessTick`) has no stated answer.

Tool calls:
- grep of manifest.go, usersetup.go, skillload.go and command.go for config-dir reads: to check whether the user setup reads the host's config directory around the seam. It does not, since manifest.go:326 passes `effectiveConfigDir`.
- sed of internal/mergeresolve/mergeresolve.go:80-135: to read how a `Run` error and a non-done outcome map to Resolve's result, which the context lacked.
