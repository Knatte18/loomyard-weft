# Card 12 — conflict-resolved-replay

**Create:**
- `internal/testkit/llmrec/testdata/conflict-resolved.json`
- `internal/mergeresolve/conflictresolved_linux_test.go`
- `plan:internal/mergeresolve#TestConflictResolved_Replays` -> `func TestConflictResolved_Replays(t *testing.T)`

**Edit:**
- `plan:internal/testkit/llmrec_test#TestRecordings_ReadersMatchTheStoredReadings`

**Uses:**
- `internal/mergeresolve#TestConflictResolved_RecordsALiveSession`
- `internal/mergeresolve#Resolver.Resolve`
- `internal/testkit/llmrec#NewWorld`
- `internal/testkit/llmrec#Embedded`
- `internal/testkit/llmrec#World.Unanswered`
- `internal/testkit/llmrec#World.Remaining`
- `internal/testkit/llmrec#World.Spawned`
- `internal/testkit/llmrec#World.Fired`

**Intent:** Commit the `conflict-resolved` recording and replay it in `tier1` in `internal/mergeresolve` (D1, D2, D4, D5, D6).

The recording:
before any edit, the card's implementer asks its parent, with `lym creel post --parent --expect-reply`, to have the operator run `TestConflictResolved_RecordsALiveSession` with `-llmrec.write` into `internal/testkit/llmrec/testdata`, since running `tier3` is the operator's call.
It reads the whole recording before committing it: its source names the command, date, Claude version, tmux version, OS, engine and model choice, and it holds no home path and no value the recorder should have placeheld.
A recording that holds a secret or a stray value is recorded again, never edited.
If the operator declines or the recording fails, the card makes no edit, and the implementer asks its parent to record the drop of this card with `lym loom decision add`, as the overview's fallback decision states; the card is then removed with `lym loom remove-card`, so no Create target of it is left owed.
Once the file lands, card 10's `TestRecordings_ReadersMatchTheStoredReadings` reads it in every `tier0` run, and this card adds its floor: the test fails when `Names()` returns no recording.
The recording and the floor add about 0.5 seconds to one `tier0` run, the per-recording figure card 10 gives.

`conflictresolved_linux_test.go` holds `TestConflictResolved_Replays`, a `tier1` test that the file name compiles only on the recording's OS, Linux; a recording made on another OS renames the file to that OS's suffix.
The test calls no `t.Parallel`, and nor do its rows, since `RunsTheWorldsLym` sets the process's `PATH` through `t.Setenv`; a comment atop the test names `PATH` as that process-global state.
Each row builds card 11's fixture on a fresh hub under a slug other than the recording's, with a fresh session id and run id, so the bindings differ from the recording's in every placeholder; the test first asserts that for each placeholder and fails naming one that does not.
Each row hands the world a `lym` wrapper the test writes in its temp tree: a script that appends its arguments to a log file and runs the `lymbin` build with them, so the rows read which `lym` verbs the replayed hooks started.
Rows:
- `ReplaysToTheRecordedOutcome`: `Resolver.Resolve` over the replay world returns resolved, the merge concluded with the recorded resolution, the readings equal the recording's, `Unanswered` and `Remaining` are empty.
  The run's events file holds the Stop stamp line, whose time is the replay clock's at that hook, followed by the bound Stop payload, so a replayed Stop event appends its stamp and payload;
  the wrapper's log holds no `creel hook-read` and no `creel hook-wait` call, so neither creel's mail verb nor its waiter started (D2, D5).
- `RunsTheWorldsLym`: the host `PATH` gets a decoy `lym` first, a script that writes a marker file, set with `t.Setenv`;
  after the replay the wrapper's log holds the edit verb, the run's edit records file holds the record of the recorded `Edit` or `Write`, stamped at the replay clock's time, and the marker does not exist, so the after-edit hook ran the world's `lym` (D2, D5).
  The record's content hash is the SHA-256 of the conflicted file's resolved content the recording holds, so the file effect fired before its hook, as the parent's added entry on hook order asks.
- `ReachesAnEffectBetweenCallsBeforeTheNextCall`: `Fired` shows the recorded Stop hook fired by the clock while `Replay.Next` stood short of the tmux call that followed it, and at that call's `OnCall` the events file already holds that Stop record, so the effect reached the wait loop between calls (D4).
- `FailsACallTheRecordingCannotAnswer`: the recording cut of the first recorded change after the launch line's `send-keys`, which the test picks from the recording and which `Runner.Start` makes while it delivers the prompt, makes `Resolve` return an error naming that call, as `resolveConflicts` returns a run's error; `Unanswered` names that call, and the merge is still in progress (D4).
- `EndsWhenOutOfAnswers`: the recording cut after the launch's prompt delivery, its calls and effects past that point dropped, leaves the wait loop reading the last answers again on the replay clock until the run's deadline; `Resolve` returns stuck, and the test's own one-minute bound is never reached, so a replay out of answers ends and does not hang (D4).
The two cut rows set the world's `ExpectUnanswered`, so its cleanup leaves `Unanswered` to them.

**ImpactSummary:** One recording joins the kit's testdata and its reader test gains a floor; the replay test is new and reaches no production code beyond the real modules it drives.
