# Card 24 — orchcli-start-flow

**Create:**
- `plan:internal/orchcli#TestStart_Flow` -> `func TestStart_Flow(t *testing.T)`

**Uses:**
- `internal/orchcli#newStartHarness`
- `internal/orchcli#startHarness`
- `internal/orchcli#startHarness.runWith`
- `internal/orchcli#fakeStarter`

**After:**
- `22-orchcli-rigs`

**Intent:**
Add `internal/orchcli`'s `tier0` start flow over the harness card 22 made (D4): a fresh start, a resume and a refusal.

`TestStart_Flow` goes in `internal/orchcli/start_test.go`, a table of three rows run through `startHarness.run`, the refusal row through `startHarness.runWith` with `readBeamFacts` stubbed and the owner-archive option set, as `TestStart_ArchivesBeforeRefusingAForeignOwner` runs it today:
- a fresh start: no strand, so the runs strand is ensured, the orch launched with the spec the config gives (permission mode, remote-control name, skills) and the watcher spawned, the abandoned phase reset;
- a resume: the recorded session is resumed over the live holder, with no second launch;
- a refusal: a beam another machine owns is refused after its owner archive ran, with no launch and no saved state.
Each row asserts the verb's envelope, the saved state, the spec the fake starter received and the strands the fake recorded, each against a literal; the prompts are compared as literals, never re-rendered through `internal/orchengine` (D5).
It asserts no unexported field.
It holds the cases of `TestStart_NoStrandLaunchesAndSpawnsWatcher`, `TestStart_FreshLaunchResetsAbandonedPhase`, `TestStart_ResumesTheRecordedSession`, `TestStart_ResumeOverALiveHolder`, `TestStart_Refusals` and `TestStart_ArchivesBeforeRefusingAForeignOwner`, so card 26 may delete each one whose rule a row holds.
It runs in about one second of one `tier0` run.
