```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff changes, I ran one concrete case through it.

**Per function or branch: the case I ran, and whether it is correct**

- `loomengine.RaddleModeAt`:
  - At off with the key false, `Decide` answers `setting`, `autoApprove` runs once, and the result is `interactive`. Correct.
  - At off with the key true, the result is `auto`. Correct.
  - At off with `autoApprove` failing, it returns `""` and the same error, and the caller records nothing. Correct.
  - At halts or full, `Decide` answers `orch`, the result is `parent`, and `autoApprove` is never called, so an unreadable key cannot fail a parent-mode run. Correct.
- `RaddleMode.AwaitsApproval`: true for `interactive` and `parent`; false for `auto` and for the empty mode. Correct.
- `raddleModeRules`:
  - The `parent` case gives the creel-ask text with the proposal path.
  - The `interactive` text is unchanged, with the shared table rules spliced in.
  - Any mode that is neither, the empty one included, falls to the auto text, as before. Correct.
- `raddleReturnNote`:
  - With an empty reason it returns `""`.
  - In `auto` with a reason, the note points at the set-aside path.
  - In `parent` with a reason, it keeps the proposal in place and names "your parent".
  - In `interactive`, it names "the operator".
  
  Correct.
- `RaddleTable`: in `parent` mode the seat is not interactive and its output is the approval record. In `auto` the output is the proposal. In `interactive` it is the approval record and the seat is interactive. Correct.
- `ApplyAutonomy`, on the raddle line:
  - At off with `AutoApprove` true, the verdict is `setting` and the result is true.
  - At halts or full with `AutoApprove` true, the verdict is `orch` and the result is false.
  - With `AutoApprove` false it stays false.
  
  Correct. No production code reads `cfg.Raddle.AutoApprove` any more, so the line is inert.
- `AutonomyForcedSetting`:
  - `motif`/`discussion.interactive` answers `(false, true)`.
  - `loom`/`raddle.auto_approve` answers `(false, false)`.
  - Any other key answers `(false, false)`.
  
  Correct.
- `autonomySettingLookup` without the `loom` case: `loom`/`raddle.auto_approve` at full falls through to the lookup's own value. The `motif` and `drift` cases are unchanged. Correct.
- `raddleWriteEnv` `Mode` closure:
  - At off the setting answers `true`, giving `auto`.
  - At off it answers `"yes"`: the type check returns the "holds yes, want true or false" error, which carries its own way forward.
  - At off the lookup fails: the error is wrapped as `read the loom.raddle.auto_approve setting: …`.
  - At full the setting is never read.
  
  Correct. `level` is read when the closure is called, not when it is built.
- `raddleWriteEnv` `StoreCold`: with a recorded `parent` mode it returns nil and stores nothing. In `auto` it stores. Correct. The test passes nil for both `level` and `setting` and never calls `Mode`, so the nils are safe.
- `raddleWrite.Call`:
  - **First call with `Mode` failing:** it returns the error wrapped with "read the run's raddle mode", and the state is left unwritten with mode `""` and the session not raised. That is consistent, and the retry reads the mode again.
  - **First call in `parent` mode:** it records `parent` and sets the session to 1.
  - **Later calls:** they keep `parent` whatever `Mode` would now answer, and `Mode` is not called again.
  - **Fresh entry in `parent` mode:** `clearLastAttempt` removes `approval.json`, and a file already gone is no error. The state's approval is cleared and the proposal stays in place.
  
  Correct. The two "way forward" clauses on the type-mismatch error (the setting's own and `fail`'s "transient, re-step") are not new: the deleted `firstMode` produced the same pair.
- `raddleFile.verify` in `parent` mode:
  - With `Approval` nil, the proposal is sent back with "no recorded approval…".
  - With a hash that differs from the approved one, it is sent back with "edited after it was approved".
  - With a matching hash, verify moves on to the board re-check.
  
  Correct. This closes a proposal that was edited after its approval, and an approval left from an earlier session, because `Call` clears the approval on a return.
- `raddleProposeVerb`:
  - **First pass in `parent` mode, session 1, `NoticeSession` 0:** the notice is posted with "waits for your approval…", then `NoticeSession` is set to 1, and the note names "your parent".
  - **Revision pass in the same session:** no second notice is posted, and the note is still worded for the parent.
  - **Pass after a return (session 2):** the notice is posted again.
  - **`notify` fails:** the verb returns the failure and `NoticeSession` stays put, so `approve` keeps refusing.
  
  Correct.
- `raddleApproveVerb`, with `parent` mode and `ProposedSession` below `Session`: it refuses, and the way forward names "your parent". The refusals for a notice not posted, an invalid proposal and a moved board name the approver the same way. An empty or `auto` mode names "the operator", as before. Correct.
- `raddleApprover`: `parent` gives "your parent"; every other mode gives "the operator". Correct.
- `wiring.go`: `level` is a closure over `runAutonomy(location)`, read when it is called. Correct.

**Findings**

None. I found no wrong result, no swallowed or misreported error, and no state left inconsistent on a failure path in the code the diff changes.

**Tool calls**

1. Read `raddleProposeVerb` in full (`internal/loomcli/raddleverbs.go:104-160`) and `raddleWrite.Call`, `clearLastAttempt` and `fail` (`internal/loomshed/raddlewrite.go:66-150`). My context held only the diff hunks of these, not the surrounding control flow where `recorded`, `needsNotice` and the error wrapping are defined.

I created no throwaway repository.
