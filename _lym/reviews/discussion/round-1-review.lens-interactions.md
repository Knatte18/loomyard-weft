```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of the record's decisions that act on the same state, then each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**

- D2 × D3 (the promoted entry keeps its record and `discussed` flag, which Record-Write seeds): held.
- D2 × D1 (batten's start guard on a stored record, while promotion keeps that record): held.
- D2 × D9 (the Sketch-as-task is marked done in the filing write; the run lock lets a status change through): held.
- D2 × D10 (`sketch` label on a raddle task; the raddle finish never makes the entry a Sketch): held.
- D3 × D9 (filed darn, tapestry and pawl entries are seeded from their stored record; darn and pawl both have a Record-Write row): held.
- D5 × D6 × D8 (new slugs checked at the gate, at approval and at filing): held.
- D6 × D8 (`depends_on` on a gone entry: D6 refuses it at approval, D8 passes and drops it): broken, F1.
- D7 × D8 (a return to Raddle-Write in interactive mode, with the earlier approval record still present): broken, F2.
- D8 × D9 (a return after steps 1–2 already ran, while each step skips when its result exists): broken, F3.
- D9 × D11 (the hand-off reads the store's proposal, which F3 can leave stale): broken, folded into F3.
- D9 × D14 × D7 (the cold proposal when the auto key is on): broken, F4.
- D7 × D9 (Raddle-File's outcome when the proposal hash does not match the approval): broken, F5.
- D12 × D13 (forks "included" against one file per session id): broken, F6.
- D12 × D13 (record-only runs have no Finalize diff size, yet D13 fits "landed runs" per recipe): broken, F7.
- D4 × D7 (no operator questions until D6 passes; auto mode has no operator): held.
- D7 × D6 in auto mode (gate attempts and the halt): held.
- D9 project or beam × D3 pawl (the project record is the Sketch whole, seeded by pawl's Record-Write): held.
- D9 step 4 × D11 (beam created at filing; BeamUp mails later with a sent-marker): held.
- Acceptance criteria D6 "third failure halts" against 3 attempts, and D8 "third halts" against 2 returns: held.
- Acceptance criterion D9 "interrupted … repeats none" against the D8 return: broken, part of F3.

**Findings**

**F1 — MEDIUM, consistency.** `decision-record.md` D6 against D8.
D6's check that `depends_on` names "only parts or entries on the board" also runs at `raddle-approve`. D7 says approval "runs D6's checks and D8's re-check".
So a weighed dependency that landed and was pruned after `raddle-propose` fails approval. D8 says such an entry "counts as landed and is named to the agent without failing the check", and Raddle-File drops the `depends_on`.
Fix: D6's `depends_on` check admits an entry gone from the board after the baseline, as D8 does.
Evidence: decision-record.md D6 bullet 3, D7 "runs D6's checks and D8's re-check", D8 bullets 1 and last line.

**F2 — MEDIUM, design.** `decision-record.md` D7 against D8.
In interactive mode the session "ends on the approval record". After a D8 return, the new session starts with the previous approval record still on disk, so it can end at once with no operator approval.
If the file is unchanged, its hash still matches the stale approval, so Raddle-File re-checks, fails again and spends a return. The run halts after 2 returns with no one having been asked.
D8 states "the revised proposal needs a new approval", but no decision clears or invalidates the approval record on a return.
Fix: a D8 return clears the run's approval record before the new session starts, and the acceptance criteria pin it.
Evidence: decision-record.md D7 "Off: … ends on the approval record", D8 "in a new session in the run's mode, so … needs a new approval".

**F3 — BLOCKING, design.** `decision-record.md` D9 against D8, D10, D11 and D14.
D9 skips every step "when its result is already there". A D8 failure happens inside step 3, after step 1 stored the approved proposal and step 2 wrote the part records.
After a return and a new approval, the rerun skips steps 1 and 2. The store then keeps the old approved proposal, and the part records come from the old split.
The effects:
- New slugs get no record, or keep the old ones.
- `lym board raddle <filed-slug>` misses the new slugs.
- D11 looks for "a proposal that filed the beam's project" and may find none.
- D14 compares the wrong proposal.

The D9 acceptance criterion "repeats none" pins this behaviour.
Fix: key each step's skip on the approved proposal's hash, or redo steps 1–2 when the approval changed.
Evidence: decision-record.md D9 opening line and steps 1–3, D8 return lines, D10, D11, D14, and acceptance criterion D9 bullet 3.

**F4 — MEDIUM, consistency.** `decision-record.md` D7 against D9 step 1 and D14.
The cold proposal is stored only by the first passing `raddle-propose`, which runs only with the key off. With `raddle_auto_approve` on, no cold proposal exists.
Yet D9 step 1 always writes "the cold proposal", and D14 reports whether the approved proposal differs from the cold one.
No decision says what the cold proposal is in auto mode. One candidate is the first gate-passing proposal, which matters again after a D8 return.
Fix: name it in D7, or have D9 and D14 handle its absence.
Evidence: decision-record.md D7 "On: … no approval", D7 "Off: … first passing call … stores the proposal as the cold proposal", D9 step 1, D14.

**F5 — LOW, design.** `decision-record.md` D7, last bound lines.
"Raddle-File files only a proposal whose hash matches the recorded approval" states no outcome on a mismatch: a Stuck return under D8's count, a halt, or something else.
The D7 acceptance criterion says only "refuses". D8's return path covers re-check failures only.
Fix: state the outcome.
Evidence: decision-record.md D7 Bound, D8, acceptance criterion D7 bullet 1.

**F6 — MEDIUM, consistency.** `decision-record.md` D12 against `support-log.md`'s Rejected alternatives.
D12 records "each session of a run, its forks included, as one JSON file per session id". The rejected alternative reasons that "concurrent gate fixers and forks would need a lock; one file per session needs none", which implies forks write files of their own.
The existing reading already sums fork transcripts into the parent session's figures (`internal/shuttleengine/claudeengine/usage.go` `SessionUsage`, `reading.Fresh += reading.ForkFresh`). A separate fork file would make D13 count fork tokens twice.
Fix: D12 states that a fork's tokens are counted only inside its parent session's file.
Evidence: decision-record.md D12, support-log.md Rejected alternatives "One usage file per run…", claudeengine/usage.go lines 295–315.

**F7 — LOW, consistency.** `decision-record.md` D13 against D12.
D12 records the diff size only at Finalize, but D13 fits a cost per 100 changed lines "per recipe and profile" over "landed runs".
Record-only recipes (motif, raddle) have no Finalize, so they have no diff size and possibly no "landed" state. Their cells are undefined: excluded, or a fixed cost only.
Fix: D13 states which runs it reads and how a recipe with no Finalize row is reported.
Evidence: decision-record.md D12 last line, D13.

**Tool calls**

- grep of rows in `contracts/recipes/darn-recipe.yaml` and `pawl-recipe.yaml`, to confirm D3's claim that darn and pawl have a Record-Write row. The manifest held only the motif recipe.

I created no throwaway repositories.
