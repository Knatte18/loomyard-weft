---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed rule keyed the hold on the prime's last level, which misses notes whose beam chain, not the prime, reaches full (self-check). D6 instead records the bug notes of every tick at every level, and a triage tick holds each unseen bug note created before the last tick that was no bug note on it."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "Named the writer for pulls boardengine runs, as proposed, but pulls outside boardengine (fabricengine/hubpull.go:128, fabriccli, hubreconcile, adoptcli, battencli, machinecli, beamcli) have no board caller above fabric to append, so D9 now says those pulls only log their losses."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "A new note by upsert leaves the GitHub issue open, since only an import closes it (internal/boardcli/intake.go intakeImport), so the dobby would list it again each interval. A refused fold's way forward is instead lym board intake import of the issue as a new note, and D2's stencil rule imports it as a new note."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
---

# Fixer report — Discussion round 1

Every finding was fixed in `_lym/discussion/decision-record.md`; `_lym/discussion/support-log.md` gained the round's entry, one rejected alternative and two ledger entries.

## Changes

- F1 (D1, D2, D5, acceptance): the intake record keeps, per issue of its listing, whether any read in the strand's life saw an outsider author.
  Every note the strand creates, folds into or relabels is marked when the record holds such an issue at write time.
  An import judges trust from the read that fetched its text.
  D1 now says an untrusted verdict is carried for an intake strand.
  The D5 rationale states the per-strand rule, and the D5 criterion gains the mixed-listing case.
- F2 (D9): `internal/configcli` writes the config events for set, unset and the editor's save (`configengine.Edit`, `configcli.go:159`).
  Every other program that rewrites config writes its own event at its call site, and `configengine` imports no `hubevents`.
- F3: dropped the D2 tier1 criterion and folded the refusal into the D9 tier1 test, now labelled D2, D9.
- F4 (D6), fixed differently: see the frontmatter.
- F5 (D5): the label-only upsert adds module labels only, and an added type label is refused with a new note as the way forward. The bound says so, and the criterion refuses a type label add.
- F6 (D7): the orch settles a `[dobby triage]` line only from `<shortname>:DOBBY`. The bound says so, as does D12's `task` line.
- F7 (D5, D8): every GitHub read runs before the write section takes the lock and passes its verdict in.
  An append outside the write section takes the lock with `lock.AcquireWriteLockWithin`, waiting at most 5 seconds, and a timeout is a logged failed append.
- F8 (D9), fixed differently: see the frontmatter.
- F9 (D8): an append outside the write section commits its line in the same hold, staging the event file alone, and a failed commit counts as a failed append.
- F10 (D2, D5): the record holds the strand's full agent name.
  The guard compares `Config.StrandName` with it, and the record names the strand while it exists.
- F11 (D2, D5), fixed differently: see the frontmatter. Other refusals name the four outcomes D2 gives the agent, never a creel message.
- F12 (D9): `Board.SetRunStatus` writes, pulled writes through `Board.writePushed`, `SetOwners` owner claims and the machine registration are named as no event.
- F13 (D6): the first-run hold is keyed on a triage stamp in the state record.
- F14 (D7): the orch reads the kept entry again after its merges and leaves the bundle a note when it now carries `outsider_text`.
- F15: the D9 criterion reads the entry only for the upsert and the decision add.
- F16 (D7): `role-autonomy.md`'s class 2 sentence names the triage exception, and the D7 review criterion checks it.

No test was added or changed, since the target is a decision record, so there was nothing to red-check.

## Self-check

- fix-consistency, LOW, D7 review criterion misses the class 2 change: fixed.
- fix-consistency, LOW, Question ledger lacks the 5-second wait and the new hold rules: fixed, with Q7 extended and Q10 added.
- fix-consistency, LOW, D12 `task` line lacks the sender restriction: fixed.
- fix-claims, MEDIUM, and fix-way-forward, MEDIUM, and fix-proposal, MEDIUM (merged), replay losses in pulls with no board caller: fixed, with D9 narrowed to pulls `boardengine` runs and other pulls named as log-only.
- fix-claims, LOW, and fix-proposal, LOW (merged), owner claims and machine registration neither evented nor excluded: fixed, excluded by name.
- fix-way-forward, MEDIUM, a refused fold's new-note upsert leaves the issue open: fixed, the way forward is now an import as a new note.
- fix-proposal, MEDIUM, the transition hold reads only the prime's level: fixed, the hold is judged per note from the last tick's bug notes.
- fix-proposal, LOW, a failed scoped commit of an event line: fixed, it counts as a failed append that leaves the line for the pusher.

## Disputed

None.

## Deferred

None.

## Rulings

None.
