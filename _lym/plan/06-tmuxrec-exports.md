# Card 6 — tmuxrec-exports

**Create:**
- `plan:internal/testkit/tmuxrec#Bindings.Bind` -> `func (b Bindings) Bind(s string) string`
- `plan:internal/testkit/tmuxrec#Bindings.Placehold` -> `func (b Bindings) Placehold(s string) string`
- `plan:internal/testkit/tmuxrec#Recorder.RecordingFor` -> `func (r *Recorder) RecordingFor(command string, bindings Bindings, startupTimeoutS int, readings []Reading) (Recording, error)`
- `plan:internal/testkit/tmuxrec#Replay.Next` -> `func (r *Replay) Next() int`

**Delete:**
- `internal/testkit/tmuxrec#Bindings.bind`
- `internal/testkit/tmuxrec#Bindings.placehold`

**Edit:**
- `internal/testkit/tmuxrec#bindCall`
- `internal/testkit/tmuxrec#placeholdCall` -> `func placeholdCall(call Call, bindings Bindings, placehold func(string) string, stdinBindings Bindings) Call`
- `internal/testkit/tmuxrec#Recorder.Recording`
- `internal/testkit/tmuxrec#TestPlaceholdCall_ReplacesBoundPathsAndFormatPIDs`
- `internal/testkit/tmuxrec#TestPlaceholdCall_HoldsAPastesBufferNameAndHubAndKeepsTheRestOfItsText`
- `internal/testkit/tmuxrec_test#TestReplay_RefusesWhatItsRecordingCannotAnswer`

**Intent:** Export from `tmuxrec` what `llmrec` needs of its call format, placeholder bindings and answer matching, as D1 decides, so `llmrec` copies none of it.
- `Bindings.Bind` and `Bindings.Placehold` are today's unexported `bind` and `placehold`, exported under those names with their bodies and docs; the unexported pair is deleted.
  Their callers move: `bindCall` calls `Bind`, and `placeholdCall` and `Recorder.Recording` call `Placehold`.
  `grep -n "\.bind(\|\.placehold(" internal/testkit/tmuxrec/*.go` found every call, none in a test file.
- `placeholdCall` takes the bindings it holds in a call's standard input as a parameter, in place of building the hub-only set itself.
  `Recorder.Recording` passes `{hub}` alone, as today, and its two tests pass the same, so tmuxrec's recordings are unchanged.
- `Recorder.RecordingFor` is `Recorder.Recording` told the bindings and startup timeout directly instead of through a `*Session`, and it holds every bound value in standard input as well.
  An `llmrec` session's bound values are long paths and ids, such as the run directory the launch pointer names, which a replay binds afresh, so its standard input holds them as placeholders.
  `Recorder.Recording` becomes `RecordingFor`'s body over `session.Bindings` and `session.StartupTimeoutS` with the hub-only standard input, so the two share one placeholdering pass.
- `Replay.Next` returns the index of the first recorded call no answer has passed yet, under the replay's lock, so `llmrec` can tell which recorded call a replay last passed and fire what preceded the next.
- Call matching reaches `llmrec` through the exported `NewReplay` and `Replay.Outside`, whose answers apply `Call.matches`; `llmrec` matches no call itself, so the matching rule stays unexported and is reused, never copied.
- The package doc in `tmuxrec.go` says that a recording `Recorder.Recording` makes holds only the hub directory as a placeholder in standard input, and one `Recorder.RecordingFor` makes holds every bound value there; the card rewrites that sentence of the doc, which lies in the file whose members `bindCall` and the deleted pair the card already changes.

Tests:
- `TestPlaceholdCall_HoldsAPastesBufferNameAndHubAndKeepsTheRestOfItsText` (`tier0`) gains a row passing every binding as `stdinBindings`, in which a bound run directory in the paste's text becomes its placeholder.
- `TestReplay_RefusesWhatItsRecordingCannotAnswer` (`tier0`) asserts `Next` in each row: 0 before any call, past a change once it is answered, and unmoved by a refused call or a read answered again.
They add about 0.1 seconds to one `tier0` run.

**ImpactSummary:** Two unexported methods become exported with their three in-package callers, one helper gains a parameter its one production and two test callers pass, and two methods are added; the stored recordings and every existing replay are unchanged.
