---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The ruling is carried out as proposed in the code: the strand name resolves to a guid through reed's state, and that guid finds the run and the opened session. The test is not as proposed. The review asked for a new TestTentAccount row with a stale running record under the same name. That case is folded into the existing code-run row (renamed ACodeRunFromASessionRunsOnTheAccountOfItsLiveStrandsRunNotANewerStaleOne) instead, since a separate row would cover the same behaviour twice. A row for an unreadable reed state is added for the new error path. Beyond the proposal, findOpenSession now matches by guid alone, so its newest-first pick and its exit-marker check are dropped. The open record's name and creation-time fields lost their last reader, so they are dropped too."
---

# Round 2 fixer-report

## Changes

- **F1** (commit `3b2eef4b0`, then `35f3f696e` from the self-check):
  - `internal/shuttleengine/tentaccount.go`:
    - `codeRunTentAccount` loads reed's state under the anchor with `reedengine.LoadState` and takes the guid of the strand whose name is `LYM_STRAND_NAME`.
    - It resolves that guid's account through the new `strandTentAccount`, which `revivalTentAccount` now shares: `findRunByStrand` first, then the opened session matched by guid.
    - No state, or no strand of that name, takes `NextTentAccount`. An unreadable state returns `LoadState`'s error unwrapped, which names both ways forward.
    - `openedTentAccount` takes the strand guid in place of a match function.
  - `internal/shuttleengine/open.go`:
    - `findOpenSession(anchorPath, strandGUID)` returns the session whose `strand.json` names the guid. The `ended` check and the newest pick are gone.
    - `openRecord` keeps `StrandGUID` alone, since nothing reads the name or the creation time now.
  - `internal/shuttleengine/rundir.go`: deleted `findRunningRunByStrandName`, its last caller gone.
  - Doc comments updated: `codeRunTentAccount`, `revivalTentAccount`, `CodeRunConfinement` (tenter.go) and the account paragraph in doc.go, both the code-run line and the open-record line.
  - `internal/shuttleengine/tenter_test.go` (`TestTentAccount`):
    - Test fields: `strands` writes reed's state under the anchor, and `damagedReed` writes one that does not parse. The `ended` and `unrecorded` fields are removed.
    - Code-run-from-a-run row: the live strand `g1` has the older running record, and a dead strand `g-dead` under the same name left a newer running record on another account. The row expects the live strand's account.
    - Opened-session row: a running record and an opened session left under the same name by dead strands, beside the live strand's opened session. The row expects the live session's account.
    - New row `ACodeRunWhoseStrandsCannotBeReadRefuses`.
  - Red-checked:
    - The stale-record row and the unreadable-state row failed against the broken code. The break made `findRunByStrand` match any running record and ignored `LoadState`'s error. Each row failed, with `onDefault` in place of `numbered` and with no refusal, respectively.
    - The opened-session row was red-checked twice: as first changed in `3b2eef4b0`, and again after `35f3f696e` trimmed its data. In the second check, `findOpenSession` was broken to accept any record, and the row failed with `TestTentAccount/ACodeRunFromAnOpenedSessionRunsOnTheAccountItsLiveStrandOpenedOn`.
    - Every break was restored, and `git diff` is empty.
  - Unverified fact the review named, now read: the code-run lookup already reads the run-directory root `<anchor>/.lym/shuttle` and the opened sessions under `<anchor>/.lym/shuttle-open`. `reed.json` sits in the same `<anchor>/.lym` directory, so a code run inside a tent reads it wherever it already reads those records. The hub has no `_tenter` policy checked out to read further.
  - Gate: `lym gate test ./internal/shuttleengine`, tier0, passed 1702 of 1702 after the final commit.

## Self-check

- fix-code-correctness, MEDIUM: making `findRunByStrand` skip run directories with no `run.json` lost the "may be live" warning that `FindRun`'s callers give. It also gave a revival in the window between adding the strand and saving its record a fresh account instead of a refusal. **Fixed as proposed** in `35f3f696e`: `findRunByStrand` and its test are as before. A code run or revival whose guid lookup misses while a directory with no record exists refuses, naming that directory, as a revival already did.
- fix-code-consistency, LOW: doc.go said an open is found by its strand's guid and name, and `openRecord.StrandName` and `CreatedAt` lost their readers. **Fixed as proposed** in `35f3f696e`: the doc line names the guid alone, and both fields are removed.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round. The review's F1 carries the earlier ruling `arbiter-r1-07d47a`, and the change above carries it out.
