```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens over the decision record's own decisions, round 2.

**Pairs checked** (line numbers are in `_lym/discussion/decision-record.md`)

- D5 / D12, `set` against approval: held for the listed keys. Broken for "stops new work", since `repair` is not refused (I6).
- D5 / D16, replanning and block ids: held.
- D7 / D10, anchors recomputed at `settle`: held.
- D7 / D13, anchors against `redo`: **broken** (I1).
- D7 / D13, `repair` claims against `next` claims: held.
- D7 / D14, one claim per package against rename blocks: held.
- D7 / D11, anchor of a moved end-of-line comment: held.
- D8 / D9, model hand-over for oversized files: held.
- D8 / D10, API error entries against completeness and `--ended`: held.
- D8 / D3, standing effort passage against the printed Agent call: held.
- D9 / D12, recalibration after the pilot: held.
- D10 / D15, `settle` refusal, `--ended` and recovery of a dead process: held.
- D10 / D15, crash between the `settle` commit and the state write: held.
- D13, D14, D17 / D15, crash between the `redo` or `--leave-out` commit and the state write: **broken** (I2).
- D10 / D13, stuck repair blocks against an area's pass: held.
- D10 / D16, an open merge against `next` and commits: held. `next` refuses, and fabric's commit guard refuses the rest.
- D10 / D18, D19, lint base after a `refresh`: held.
- D11 / D17, block proof against whole-range proof: held.
- D12 / D13, D15, `redo --pilot` against settled non-pilot blocks: **broken** (I3).
- D12 / D14, pilot blocks against wave order: held.
- D13 / D14, a cleared green while later-wave leads run: held.
- D13 / D16, a file's base after `refresh`: held.
- D13 / D17, a partial undo refused by `redo` and `--leave-out`: held.
- D14 / D16, a half-undone rename against wave gates: **broken** (I4).
- D14 / D17, a rename re-run after `--leave-out`: **broken** against the Bound (I7).
- D16 / D17, `refresh` after `--leave-out`: **broken** (I5).
- D4 / D15, lead limit and continued leads: held.
- D15 / D12, `lead` refused while approval is lapsed: held, since `next` also recovers dead claims.
- D17 / D14, D15, green at `HEAD` against records commits: held, since those land on the records branch.
- D18, D19 / the added entry: **broken** (I8).
- Acceptance criteria and Constraints against the decisions they name: held, except that no criterion covers I1 to I5.

**Findings**

- **I1: MEDIUM, design, line 388 (D13).** `redo` puts files back to their base but does not say the blocks' anchors are recomputed.
  - D7 (lines 159, 166-169) recomputes anchors only after an accepted block and calls `refresh` the one other step that needs replanning.
  - Case: the short block settles and adds or removes a comment at a token, and `settle` shifts the long block's anchors to match. `redo` then restores the base text, and the long block's anchors point at the wrong comments.
  - The block then edits or is judged on the wrong comment, and the proof can reject it until it is stuck.
  - Fix: `redo` replans the blocks of the files it puts back, as `refresh` does.

- **I2: MEDIUM, design, line 438 (D15), with lines 394 and 411.** A crash after a `redo` commit and before the state write leaves the area's old pass standing.
  - D15 derives only a block's status from commits. The area's pass and the wave's green live in state alone.
  - After the crash the blocks correctly read as pending, but the pass and green are still recorded. Once the blocks settle again, `finish` finds a pass, so the redone work is never sampled. The next wave can also open on the old green.
  - Fix: a pass and a green count only when no later commit names a block of that area or wave as reopened or left out.

- **I3: MEDIUM, design, line 348 (D12).** `redo --pilot` has no stated effect on settled non-pilot blocks in the same files.
  - In the text campaign one source file can stand in two blocks (line 152). An approval can lapse mid-campaign (line 358), after which a new pilot is the natural step.
  - Putting a pilot block's file back to its base also erases the other kind's settled block there. That block's commit still makes it count as settled (line 438), so its lost work is never redone.
  - Fix: `redo --pilot` also reopens and names every settled block of the files it puts back.

- **I4: MEDIUM, design, line 484 (D16), with lines 409-417 (D14).** A rename that `refresh` undid in part leaves a tree that does not build, while D14 runs renames only after the last wave.
  - `refresh` can reopen blocks in several waves. The earliest wave must then be gated green before `next` hands out a later one, but callers and definition now use different names, so that gate is red.
  - Repair blocks then patch by hand what the queued rename block would do.
  - Fix: a rename that `refresh` reopened runs before the reopened blocks are handed out.

- **I5: MEDIUM, design, line 485 (D16), with lines 438-439 and 515-517.** A `refresh` after `finish --leave-out` brings the left-out area back.
  - D16 makes the blocks of every campaign file the parent changed pending, with no exception for left-out areas. New files also join the area of their directory. D15 lets the later commit win.
  - D16 step 3 puts a `refresh` right before the end, so an area the operator dropped can become pending again and stop `finish`.
  - Fix: `refresh` takes the parent's version in a left-out area but keeps the area left out.

- **I6: LOW, consistency, line 116 (D5), with line 357 (D12).** D5's Bound says a lapsed approval "stops new work", but D12's list does not include `repair`, which prints a worker's Agent call (line 383).
  - Fix: add `repair` to D12's list, or narrow D5's wording.

- **I7: LOW, consistency, line 524 (D17).** The Bound says `--leave-out` "leaves none of its changes in the diff".
  - The way forward at line 520 is a `redo` of all the block's areas and then `--leave-out`. That reopens the rename (line 392), and its re-run may write any file in scope (line 419), the left-out area included.
  - Fix: say in the Bound that a later rename may still write there.

- **I8: LOW, consistency, lines 545, 573 and 650-652.** The added entry (lines 599, 603-605) says the rationales name scribe's commit 9b33f03 and that the open risk is replaced.
  - D18 and D19 still say "Scribe 1.1.0", and `## Open risks` still asks the parent the answered question. The support log still lists it as open (`_lym/discussion/support-log.md:135`).
  - Fix: make the edits the entry prescribes.

**Tool calls:** none. The inherited context held everything the lens needed, and I created no throwaway repository.
