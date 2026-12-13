```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this round's fix changed.

1. **MEDIUM**: `internal/beamcli/dobbytriage.go`, `filingRunsInFlight` (the `NoRun` release). A filer whose batten record this machine's prime does not hold reads as not in flight, so its follow-up notes are sent while the run is still driving.
   - Input: a note whose filer's board status is `running · Darn-Write`. The run drives on another machine, this prime has no local batten status file for it, and origin's child record reads running.
   - `ReadBattenRecord` reads only the local file (`internal/pairteardown/followup.go:47-48`), so `BattenFound` is false and `BattenStarted` stays false. The child record still falls back to origin (`runread.go:286`).
   - `Derive` then skips `Running` and `Starting` (`runfsm/state.go:105-106`) and returns `NoRun`, since `Released` is false. `NoRun` is in the release list.
   - Before the fix, the shared board status held these notes. The description's Tests and Design text and README.md:90 still say a note waits until the run lands, halts, pauses or is cancelled.
   - `handover.go` reads the batten record from origin separately (`handover.go:241`, `:310`), so a local read is not known to see another machine's record.
   - Not verified: how often a prime's records checkout holds another machine's batten record between ticks.
   - A change to consider: when no batten record is found, let a found child record decide (not in flight only when it reads blocked, failed, awaiting, paused or done). Otherwise hold the notes; `beam.triage_batch_min` still bounds the wait.

Checked with no finding:
- `filingRunsInFlight`'s read-error branch and the episode keys, which cannot collide between filer and note slugs.
- `triageNotes`' changed signature and its callers.
- The removal of `RunStatusState` and of `boardDir` in `cli.go`.
- `applyReinterpretations` with `FlagEntries`, whose board read runs under the same lock conditions as `RenamedAccountLetters`.
- `FlagTriageBatchCapEntries` on an unreadable board, a done note, a beam, a task and a note with other run settings.
- The new and changed tests, each shown failing in the red check.

Throwaway repositories created: none.

Tool calls:
- One grep for how batten records travel between machines; my context held only `ReadRun` and the local batten read.
