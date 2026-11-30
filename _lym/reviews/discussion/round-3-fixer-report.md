---
dispositions:
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "The fix records whether the listing holds an outsider author in the intake record when the agent starts, since the starter already lists the issues with their authors then; `lym board intake list` from the intake strand only prints the recorded listing. The dobby also starts its agent on the listing less its failed set, so one outsider issue whose import keeps failing does not mark every later intake note."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "The proposal chases each covered stall beam.halt_chase_min after the lift. D4 and D7 stalls chase with no beam.halt_chase_min wait, so the fix chases each on its own kind's interval counted from the lift, as liftStall counts an unchased stall's interval from the lift (internal/dobbyengine/severe.go:302-306)."
---

# Round 3 fixer-report

Every change is in `_lym/discussion/decision-record.md`.

## Changes

- **F7.** Scope In gains a bullet for a run halted at one of its own batten rows.
  In Scope Out, the existing chase and the severe post stay as they are but for two widenings: batten halts (D5) and D9's precedence.
  D5 gains a paragraph:
  - the chase and the severe post read runs whose batten status is `blocked`, `failed` or `awaiting`;
  - the halt facts come from the batten run's stop record in the prime, read as `childHalt` reads them;
  - the driver lock is the prime's (`RunView.DriverLockHeld`), and D4 reads the batten run's own arbiter directory;
  - an unstamped halt or one stamped `settle: orch` is chased and laddered as severe, and one stamped `settle: operator` is posted.

  D5's rationale says why.
  D3 says batten wires no hand-over seam, so its driver hands back and D5's chase covers the halt.
  The Constraints line on the existing chase names the widening.
  New D5 acceptance rows cover a Land halt with no stamp, with `settle: orch` and with `settle: operator`.
- **F8.** D2 is retitled and states that `sheddriver.TacklerCall` renders its prompt before it writes its attempt record.
  Its rationale ties this to D3's tackler hand-over.
  The D2 acceptance bullet gains the tackler tier0 test in `internal/sheddriver`, which fails on the merge base.
- **F9** (fixed differently, see frontmatter).
  D15 adds the provenance mark, a new `outsider_text` board field that no verb clears. It is set:
  - by an import from any caller whose issue or carried comment has an author other than the token's login, or an author that does not read;
  - by every intake-strand write when the recorded listing holds such an author.

  A merge carries the mark, and `lym board intake list` from the strand prints only the recorded listing.
  D10's intake record holds the outsider fact.
  D13 leaves marked notes for the operator besides the live author check, and lists a mailed note again when it gains the mark.
  A merge of unmarked notes lists nothing.
  A failed per-issue author read leaves the note owed.
  D14 promotes no marked note and merges no note left for the operator into one it promotes.
  Line 278's claim is rewritten.
  New acceptance rows cover D13, D14 and D15.
- **F10.** D15's guard is rewritten as an allowlist over the net change, judged where `checkTaskCreation` runs.
  Only the two upsert forms and an allowed import pass, and every other change is refused whatever verb made it.
  A fold into a project is refused as a fold into a task is.
  Writes through `writePushed` skip that point; no board verb reaches them today, and any verb that comes to reach them takes the same refusal.
  The bound that the guard trusts the strand name (`internal/boardengine/doc.go`) is stated.
  The D15 acceptance row adds remove, set-status, set-deps, rename and a fold into a project.
- **F11.** D9 now says that every cover, severe or slow, lasts only while its covering stall stands.
  After it ends, a covered stall that still stands, or a later one at that key, is chased on its own kind's interval, and only a severe kind is posted.
  The slow-only cover after an ended stall is gone, and so is the chased-keys memory that outlived the stall.
  A chased stall now leaves the severe memory when it ends.
  The rationale and the Constraints line are aligned.
  The acceptance row "a D4 stall that ends, then a slow stall at the same key, is not chased" now says it is chased and never posted.
  A new row: a question chased and answered, then an idle stall at that row, is chased.
- **F12** (fixed differently, see frontmatter).
  D9 now says that a covering stall a pause holds after its chase covers nothing once the pause lifts.
  Each stall it covered that still stands and was never chased is then chased, and under `full` a severe kind is posted one interval after that chase.
  New acceptance row: a D7 chase, a covered question, then a pause and its lift.

No test was added or changed, since the target is a decision record, so no red-check applies.
No gate covers this round's target.

## Self-check

- fix-claims, LOW: D5 said the driver stamps the halt facts "on the prime's stop record", but they sit on the status history entry the stop record names.
  Fixed: it now says "on its status and stop record in the prime".
- fix-consistency, LOW: D4 did not mention batten runs.
  Fixed: D4 now reads a batten-row halt's attempt from the batten run's arbiter directory under the prime's lock, and has a new acceptance row.
- fix-consistency, LOW: the D13 auto-mode assumption did not name the provenance mark.
  Fixed.
- fix-consistency, LOW: the parent's "Added after Discussion" entry names only a fold into a task.
  Deferred: that entry is the parent's record, and only the parent changes it, through `lym loom decision replace`.
  D15 now carries the wider rule, which agrees with the entry.
- fix-proposal, MEDIUM: an `awaiting` batten run was still outside the chase.
  Fixed: D5, Scope Out and a new D5 acceptance row now include `awaiting`.
- fix-proposal, MEDIUM: one outsider issue whose import keeps failing marked every later intake note.
  Fixed: D11 starts the dobby's agent on the listing less its failed set.
- fix-proposal, MEDIUM: the labels-only allowlist bullet refused the provenance mark write.
  Fixed: the bullet now allows the mark.
- fix-way-forward, MEDIUM: the D9 action did not reach a batten-row halt.
  Fixed: D9 names `lym batten run` or `lym batten goto` from the prime.
- fix-way-forward, MEDIUM: refusals named `lym board intake`, which cannot do what was refused.
  Fixed: a refused upsert names an import or a new note.
  A status change, a removal, a rename, a prune or a merge names leaving the change to the orch or the operator through a creel question to the parent.
- fix-way-forward, MEDIUM: a note whose author read always fails stayed owed forever.
  Fixed: an issue GitHub answers as not found leaves the note for the operator, with a matching D13 acceptance row.
- fix-way-forward, LOW: the permanent mark left no route back to triage.
  Fixed: D15 states that the mark is permanent on purpose and that the operator promotes a vetted marked note by hand.

## Disputed

None.

## Deferred

- From the self-check: the parent's "Added after Discussion" entry still names only a fold into a task.
  It is the parent's record, which this fixer does not rewrite.
  The parent can align it with `lym loom decision replace`.

## Rulings

None.
