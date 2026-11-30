---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The hold moved up as proposed. The proposed row with pauseCovered false, true would hold before the arbiter call, so the row uses false, false, true. Its call list alone is the same with the hold on either side of the on-disk build read, so the row also changes the build during the pause and asserts the later label."
  - id: F2
    disposition: fixed-differently
    reason: "The settle file is made read-only inside the Judge call. The proposed wantHandBack and wantHaltsAtRow 1 cannot hold: the read-only file also refuses the hand-back record, and a halt at an awaiting entry counts only through a hand-back record on disk (stopcount.go, CountAtRow and haltHandedBack). The observed count was 0. The row asserts ExitHandBack, no release or spawn, class review-escalation, count 0 and the recording failure in the stop report."
  - id: F3
    disposition: fixed-differently
    reason: "The file is made unreadable inside the Judge call as proposed. The hand-back record cannot be appended either, so the row asserts ExitHandBack and the arbiter refusal in the stop report instead of a hand-back settle record."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Round 1 fixer report

## What changed

- F1: `handOverOnNewerBoardCopy` holds the pause before it reads the on-disk build. Its doc says so, and that `err` may be the hold's own error. New `TestGoDriver_Settle` row for the pause.
- F2, F3: new `TestGoDriver_Settle` rows for a hand-over that cannot be recorded and for unreadable settle records.
- F4: the `handOverOnNewerBoardCopy` doc and `internal/sheddriver/doc.go` name the unreadable settle records.
- F5: the `handOverTo` doc says the retrack happens only on an unrecorded hand-over.
- F6: the amendment-target row of `TestCall_SpawnPath` answers the target only once the worktree snapshot has been read.
- F7: the blast radius is `shed`. The summary's bullet on the amendment row matches F6.
- From the self-check: the two permission rows skip on Windows and as root; the doc comment limits the hold to a wired seam; `doc.go` and the summary's bounds name the unrecorded hand-over; the summary's test list names the new rows.

## Commits

- `e6e9b4bfa`: F1 to F5.
- `d338da3e8`: F6, with a `Loosened-Check:` trailer for the ordering the row no longer checks.
- `a85981301`: restores the `d.trackStop(stop, untracked)` line in `handOverTo`. `e6e9b4bfa` committed it removed: it was my red-check break, the restoring edit failed, and the commit ran in the same message.
- `fc2abceae`: self-check fixes.
- `10e86e695`: after the report was first written, a check flagged the `handOverTo` doc comment's F5 sentence for a wrapped line break. It is now two sentences, one per line.

`a85981301` says "the previous commit" dropped the line; it was `e6e9b4bfa`, two commits back. `fc2abceae` says so.

## Red checks

Run through `lym gate test` on tier0 with `-run 'TestGoDriver_Settle|TestCall_SpawnPath'`, with all four breaks in place at once. Each new or changed row failed:

- Hold moved back below the on-disk read: the pause row got build `newbuild1234`, want `laterbuild12`.
- `trackStop(stop, untracked)` removed: the unrecorded hand-over row got class `stale-build`.
- Return removed on unreadable settle records: that row's stop report lacked "the arbiter refused the stop: ".
- Amendment target read moved into `NewCall`: the prompt lacked `Plan-Burler-Review`.

The skip added afterwards changes no assertion.

Final run, after `10e86e695`: `lym gate test ./internal/sheddriver ./internal/shedarbiter`, tier0, 516 passed, 0 failed, 0 skipped. `lym loom validate-description` is ok.

## Self-check

- fix-consistency, LOW, summary test list stale: fixed.
- fix-consistency, LOW, restore commit message names the wrong commit: fixed-differently; the later commit `fc2abceae` corrects it, without rewriting history.
- fix-code-correctness, LOW, permission rows have no Windows or root skip: fixed.
- fix-proposal, MEDIUM, the same missing skip: fixed (merged with the above).
- fix-proposal, LOW, doc overstates when the hold happens: fixed.
- fix-affected-set, LOW, summary test list stale: fixed (merged with the consistency finding).
- fix-affected-set, LOW, hand-back lists omit the unrecorded hand-over: fixed in `doc.go` and the summary. The `handOverOnNewerBoardCopy` doc is unchanged, since that case returns `settled` true and `handOverTo` documents it.

## Disputed

## Deferred

## Rulings
