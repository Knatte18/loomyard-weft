# Card 10 — llmrec-readers

**Create:**
- `plan:internal/testkit/llmrec#ReadRecording` -> `func ReadRecording(rec Recording, configDir string) (Readings, error)`
- `plan:internal/testkit/llmrec_test#TestRecordings_ReadersMatchTheStoredReadings` -> `func TestRecordings_ReadersMatchTheStoredReadings(t *testing.T)`

**Uses:**
- `internal/shuttleengines#NewForWorktreeWithSeams`
- `internal/shuttleengines#ProjectDir`
- `internal/testkit/llmrec#Names`
- `internal/testkit/llmrec#Embedded`
- `internal/testkit/llmrec#Readings`
- `internal/testkit/llmrec/doc.go`

**Intent:** Run the Claude engine's readers over a recording without spawning, as D4 and D5 decide, so a reader that drifts from what was recorded fails every gate.

`ReadRecording` builds the engine set through `shuttleengines.NewForWorktreeWithSeams` with its config directory seam at `configDir`, writes the recording's provider-file effects there under bindings that put the config directory at `configDir`, and reads, through the `shuttleengine` interfaces the engine `EngineSet.Lookup("claude")` returns implements:
the startup classification (`Engine.Startup`) of each captured screen, the output of each `capture-pane` call;
the signal kinds `ParseSessionSignals`, reached as `shuttleengine.SessionSignalParser`, reads over events-file lines built from the hook effects marked `Recorded`, one bound payload line per effect in capture order;
and the transcript reading, `LocateSessions` over the recorded cwd and `ReadSession` of each located session.
The built lines carry no stamp lines, since the kit cannot name the engine's stamp format and the parser reads a signal's kind from its payload line alone.
It returns them as `Readings`; the turn-end readings and the outcome are read by the replay alone and are left as recorded.
The stored readings are never `ReadRecording`'s output (card 11): the signal kinds the engine's parser read from the live events file, the startup classification the live engine's `Engine.Startup` gave each recorded `capture-pane` answer, and the transcript the live engine located.
So a reader that reads a recording differently from how it read the live session fails here, and so does one that drifts later.
The events file itself, stamps included, is read only in the `tier1` replay tests.

`TestRecordings_ReadersMatchTheStoredReadings` is `tier0` in the kit's external test package and loops over `Names()`:
for each recording `ReadRecording`'s startup, signal and transcript readings equal the stored ones,
and `shuttleengines.ProjectDir` over the recorded config-directory placeholder and cwd gives the recorded project directory, so a Claude version that encodes it differently fails (D4).
Before card 12 lands its recording the loop holds no case; card 12 adds the floor that fails the test when `Names()` is empty.
It adds about 0.5 seconds per recording to one `tier0` run.
