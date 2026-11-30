---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "D5 now tells the driver park marker from the plan-ahead `parked` mark and exempts halts that are waits by design. The proposed AC row 'a D3 hand-over whose successor failed to spawn is chased' was not added: the hand-over retracks the stop as stale-build, and recordHalt stamps every halt tracked under a non-empty class (internal/sheddriver/stopidentity.go:255), so that halt stays the existing chase's. The wait-by-design test reads a recorded reason as well as the empty class, since classOf also gives the empty class to a restep or a network failure (stopidentity.go:43-44)."
  - id: F2
    disposition: fixed-differently
    reason: "Precedence splits severe kinds from slow kinds: a slow kind's chase covers only slow stalls. The proposed AC row chained a question stall and then a D7 stall after one D6 chase, but under the proposal's own rule the question chase would cover the D7 stall. So the row became two cases, D6 then a question and D6 then D7. The Constraint and Scope Out lines name the change."
  - id: F3
    disposition: fixed-differently
    reason: "Authors are read through hubissues by the issue numbers the note records, covering the issue and every comment on it. The agent is not asked to record a comment's author on a split note, since that agent reads outsider text and could write a false author. D15's guard requires every note the intake strand files to record an issue of its listing."
  - id: F4
    disposition: fixed-differently
    reason: "The chased keys stay in the state record until the stop key or row moves on. After the chased stall has ended, its key covers only slow stalls, so a fresh severe halt at the same key is still chased. Covering every later kind would silence a real re-halt. An AC row pins that case."
  - id: F5
    disposition: fixed-differently
    reason: "The new kinds' chase and severe intervals run on awake time over the state record's sleeps. The three existing kinds keep their wall-clock intervals, because the Constraints keep those kinds unchanged. The proposal's two options were all kinds on awake time, or the new kinds on wall clock."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Beam-Await and the raddle split approval are declared waits as proposed, but the raddle wait counts only in interactive mode. In perch mode the split perch reviews the proposal and nothing waits on the operator (internal/loomcli/raddleverbs.go, needsNotice excludes RaddleModePerch)."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "The labels exception is mechanical: an upsert that only adds labels to an existing entry. 'The labels of an entry the agent just folded into' would need a record of the session's folds. A new note must record an issue of the listing. Creel mail and file edits are stated as bounded by the stencil's text alone."
  - id: F10
    disposition: fixed-differently
    reason: "D13 records the observed result of `gh api user` and the REST docs page. A pass whose login does not read mails nothing and marks nothing as mailed, rather than leaving every note to the operator. Under the proposal, mail-once would have kept those notes from triage for good once the login read again."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "The intake record keeps the starting orch and D12 posts to it, as proposed. The owner-machine refusal names asking the prime's orch or the operator there as its way forward instead of the machine alone, since an orch off that machine cannot move to it."
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed-differently
    reason: "The last listing time and the failed set live in the state record as proposed. `lym board intake start` does not read the set, rather than clearing it, so the verb never writes the dobby's state record. The rationale now says the listing already skips imported issues (internal/boardcli/intake.go intakeList), so the set guards repeated import failures."
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed-differently
    reason: "Under true or full the chase replaces the notice. The notice still goes while the chase is held by a pause or its send fails, so a hold is never left with no line."
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed
---

# Fixer report — discussion round 1

Every premise held against the code; every finding was fixed in `_lym/discussion/decision-record.md`, and the round is noted in `_lym/discussion/support-log.md`.

## Changes

- F1 (fixed differently): D5 defines a wait by design as an awaiting stop under the empty class, read from a reason the stop record gains.
  It lists the declared waits: the wait-reminder rows, `Beam-Await`, the interactive raddle approval, the plan-ahead `parked` mark and `runfsm` Parked.
  The `driver-parked` marker is no declared wait.
  The Constraints gain the park-writer facts, and AC D5 gains rows.
  Evidence: `internal/sheddriver/drivehandback.go:199`, `internal/loomshed/dependencyawait.go:150`, `internal/sheddriver/stopidentity.go:43-59`.
- F2 (fixed differently): D9 splits the kinds into severe and slow and limits what a slow chase covers.
  The Scope Out and Constraint lines name the change, and AC D1/D9 gains rows.
- F3 (fixed differently): D13 reads the authors of each recorded issue and its comments through `hubissues`.
  D10 and D15 make every note from the intake agent record its listed issue, and AC D13 and AC D15 gain rows.
- F4 (fixed differently): D9 keeps the chased keys in the state record, and an ended severe chase covers only slow stalls; AC rows for both cases.
- F5 (fixed differently): D9 puts the new kinds' intervals on awake time and states that the existing kinds keep wall clock; AC D1/D9 and AC D6 gain the sleep case.
- F6: D8 names the bound as a coarse ceiling over the phase's per-run sum, cites `reportengine.ComputeTiming` and `TimingReport.Phases`, and fixes a 30-day window as a constant.
  Recipes outside `runRecipes` take the fallback.
  The Constraint line and AC D8 match.
- F7 (fixed differently): `Beam-Await` and the raddle split approval in interactive mode are declared waits; AC D6 and AC D8 gain them.
- F8: D13 takes only notes whose autonomy resolves to `full` through `hubgeom.TaskSettingChain` and `dobbyengine.LookupAutonomy`; AC row.
- F9 (fixed differently): D15 gains a Bound paragraph: the guard refuses other upserts, body edits, `run_settings`, `profile` and `depends_on` writes and merges.
  Closes are refused outside the recorded listing.
  AC D15 is extended.
- F10 (fixed differently): D13 records the observed `gh api user` result and the docs page; a pass whose login does not read mails nothing. AC row.
- F11: D12 concludes on an ended strand, the `done` completion line the stencil requires, or the timeout; AC row.
- F12 (fixed differently): D10's verb refuses off the owner machine with a reachable way forward, and the record keeps the starting orch, whom D12 posts to; AC D10 rows.
- F13: D4 gains the `driverStartGrace` wait and the live arbiter-role strand check, with the shuttle lookup named as new work.
  D5 reads the same check.
  AC D4 rows.
- F14 (fixed differently): D11 keeps the last listing time and the failed set in the state record; AC D11 rows.
- F15: D13 counts a note new at its first sighting and marks it mailed only on a successful send; AC rows.
- F16: D10 names the agent's parent, the rendered directives and engine parity through `internal/shuttleparity`'s tier0 seat tests; AC D10.
- F17: D4's attempt-number sentence is dropped.
- F18 (fixed differently): D7 says the chase replaces the notice under `true` and `full`, except while the chase is held or fails to send; AC D7.
- F19: D7 gives a verify marker the `beam.gate_hold_min` bound from `Started`; a factor of 0 turns only the gate stall off. AC D7.
- F20: D6 opens the stall after the quiet window and chases it `beam.halt_chase_min` later; AC D6.
- F21: D3 reads the settle records through `handedOver` at the awaiting stop; AC D3.
- F22: D12's no-report line names the start time, and issues still open are listed again.
- F23: D15's release refusal names leaving the release to the orch or the operator.
- F24: D11 refuses a value below 5 at load; AC D11 gains a config row.

- Gate repair: the plan-writer note cited `internal/shuttle`, which does not exist; it now cites `internal/shuttleengine`, the package that records a strand's launch.

No test was added or changed: the target is a decision record, so nothing was red-checked.

## Self-check

Every fork returned a report.
Duplicate findings across lenses are merged into one line.

- fix-proposal BLOCKING: an ended chased stall still covered a fresh severe halt at its key. Fixed: D9 limits an ended chase to covering slow stalls, plus an AC row.
- fix-proposal BLOCKING: the author check read an author the intake agent wrote. Fixed: authors come from `hubissues` by recorded issue number, and the guard requires every intake note to record a listed issue.
- fix-claims MEDIUM, fix-proposal MEDIUM: the empty class also covers a restep or network failure. Fixed: the stop record gains the reason for its empty class, and AC D5 gains the row.
- fix-claims MEDIUM, fix-consistency LOW: a failed-successor hand-over and an escalation-class hand-back are stamped by `recordHalt`, so neither is D5's. Fixed: D5 and the AC D5 rows corrected.
- fix-consistency MEDIUM: D5's live-arbiter check lagged D4's. Fixed: D5 reads the arbiter-role strand as D4 does.
- fix-proposal MEDIUM: the raddle wait exempted perch mode. Fixed: interactive mode only, plus an AC row.
- fix-way-forward MEDIUM: notes listed apart during an unreadable login were lost to triage. Fixed: such a pass mails nothing.
- fix-way-forward MEDIUM: a note's beam had no lookup. Fixed: `hubgeom.TaskSettingChain` over the note's slug.
- fix-claims LOW: "every hand-back" ignored a friction-failed done. Fixed in D5 and the Constraints.
- fix-claims LOW: shuttle has no lookup by role. Fixed: D4 and the plan-writer note name it as new work.
- fix-proposal LOW: replacing the notice left a held chase silent. Fixed: the notice goes while the chase is held or fails, plus an AC row.
- fix-way-forward LOW: the owner-machine refusal pointed at an unreachable machine. Fixed: it names asking the prime's orch or the operator there.
- fix-consistency LOW: the Question ledger was stale for D4 and D13. Fixed in `support-log.md`.
- fix-consistency LOW: AC D6's "park mark" was ambiguous. Fixed: it names the plan-ahead `parked` mark.
- fix-way-forward out-of-lens note: the listing skips imported issues. Fixed: D11's rationale says so.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
