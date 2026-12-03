```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens, covering every caller, reader, test, doc and rule the changed symbols and behaviours reach.

**Per-change set (covered or not)**

1. **`stopRecorded` split into `recordStop` plus the strand removal** (`internal/shuttleengine/stop.go`)
   - Callers: `StopStrand` (`stop.go:169`), `StopStepRuns`/orphaned (`stepstop.go:158`) and Attach's earlier-strand stop (`attach.go:240`). All still call `stopRecorded` and keep record-then-remove, with a record error leaving the strand untouched. Covered.
   - `stop_test.go:152,189` drives `stopRecorded`'s record failure, and its comment still holds. Covered.
   - Audit map in `completionsignal_enforcement_test.go:9-11,158`: the key and its prose moved to `recordStop [Errorf]`, which is where the one `Errorf` now sits. `stopRecorded` now returns the error unwrapped. Covered.
   - `shuttleengine/doc.go` Stop verb section: the record-then-remove text is unchanged and still true. Covered.
2. **New `Runner.RecordInterruptedStop`**
   - Its only caller is `orchcli/cli.go:265` (wired as `c.recordStop`), used in `stop.go:118`.
   - `shuttleengine/doc.go` Stop verb section names it. Covered.
   - The test fake in `cli_test.go` covers it. Covered.
3. **`stopOrch` records the orch run as stopped and interrupted before removal**
   - Callers: `beamDown` (`stop.go:61`) and `stopCmd` (`stop.go:157`). Neither result shape changed. Covered.
   - Docs: `orchcli/doc.go` and the `stopCmd` Long text are updated. `orchengine/doc.go` "Continuing after a reboot" (`:242-255`) says nothing that has gone false. `docs/overview.md:814` only lists the verb. Covered.
   - Readers of a stopped+interrupted record:
     - `sweepOrphans` keep (`rundir.go:434`).
     - `resumableAfterInterruption` and `resumeInterrupted` (crash resume of the orch role). The orch's resume start sets `ResumeSessionID`, so `resumeInterrupted` returns early.
     - `unfinished` in `carryover.go:127` already counted a running-with-gone-strand run as unfinished, so stopped changes nothing there.
     - `reportStoppedSession` now fires a session-end report for the orch session on stop. That is the same path `StopStrand` takes, and no doc claims otherwise.
     - Covered.
4. **`start` sets aside `spec.ResumeRunDir` once the new session is up** (`run.go:686`)
   - Every `Runner.Start`/`StartSession` caller that sets `ResumeRunDir`:
     - orch resume (`orchcli/start.go:955`): state `RunDir` is replaced by the new run's dir at `start.go:899`.
     - PR-Review (`landingshed/prsession.go:325`): `rec.RunDir` is replaced at `:337-340`.
     - sampler (`loomshed/samplersession.go:398`): replaced at `:412-415`.
     - crash resume (`crashresume.go:75`): `pred.runDir`, already set aside via `takesPlace`, so a double mark is a no-op through `markNoResume`.
     - None of them goes on resuming from the old directory. Covered.
   - Relaunch paths (`relaunch.go:49`, `accountrelaunch.go:339`) set `ResumeRunDir = run.runDir` but call `engine.Prepare` directly, not `start`, so they never set aside their own live run. The summary's claim holds. Covered.
   - Tests reading `NoResume`:
     - `crashresume_test.go:110,174,229`: the `otherOutputs` rows run no resume, so `ResumeRunDir` is empty and they are unaffected.
     - `run_test.go:1161` is the new assertion.
     - Covered.
   - Docs:
     - `shuttleengine/doc.go:134` is added.
     - The `RunState.NoResume` field doc (`rundir.go:196`) still holds: a resume start of the same role takes the run's place.
     - The `sweepOrphans` doc is unchanged and true.
     - Covered.
5. **`orchcli` TestMain seeds an account home**: test support only, so nothing outside it reads it. Covered.
6. **Commit messages**
   - No `Pattern-Departure:` trailers.
   - The `Root-Cause:` trailer on `4f9681579` names the defect the diff removes: the strand was removed without a stop record, so the sweep took the directory as an orphan.
   - The claim that the directory "is swept after the resume" holds: the old orch directory becomes stopped, interrupted, NoResume and strandless, so `rundir.go:434` no longer keeps it.
   - Covered.
7. **Declared PATTERN changes**: none declared, so nothing to land.
8. **Stencil wording**: the diff changes no stencil.

**Findings**

None. Every caller, reader, test, doc and rule the diff's changes reach is left correct.

**Tool calls**

1. A grep for `stopRecorded`, `orch stop` docs and set-aside/NoResume mentions outside the diff, to find other callers and docs. My context held only `StopStrand`.
2. Reads of `docs/overview.md` (`orch stop`), `shuttleengine/doc.go:125-175` and the `orchengine/doc.go` "Continuing after a reboot" section, to check the surrounding docs the diff did not touch.
3. A grep of `_test.go` files for `NoResume` and `ResumeRunDir`, to find existing tests that could assert the old no-set-aside behaviour.

No throwaway repository created.
