---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed \"neither listed nor held at that tick\" can read as dropping an already held note from the held set, which persists across ticks (internal/dobbyengine/triage.go TriageState.Held); D8 instead says the note is not listed and the held set neither gains nor loses it, and the carry applies to both recorded sets."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
---

# Round 1 fixer report — discussion

F12 and F13 are `decision`-class findings held by the parent; no ruling reached this round, so the record still carries their Open risks lines.

## Changes

All changes are in `_lym/discussion/decision-record.md`.

- F1: the D3 config row is split into three rows: beam.autonomy, which is `operator` at every level; the four triage keys, also `operator` at every level; and every other per-worktree or `run_settings` key, which is `operator`, `orch`, `orch`. A Bound line under D3 states what the last row lets the orch set and that no orch write raises a level. The rationale now names this bound as a change. The D3 criterion checks the beam.autonomy and triage-key rows.
- F2: the queue-move row is `operator` at every level, as in `contracts/orchrole/orch-role.md:42`. The D3 criterion checks it.
- F3: D3 adds the verdict `held`, and the sentence after the verdict list maps each verdict to one behaviour at a site. The two over-BLOCKING and past-budget accept rows read `held` at `full`. A new row, "the arbiter accepts a review round past its spent budget", reads `none`, `lym`, `none`. The D3 and D4 criteria name `held` and the arbiter row. The "An `operator` cell at `full`" sentence is kept for the rows that still have one.
- F4: D8 adds the due-on-probe-tick trigger, and the D8 broad test gains a row for it.
- F5 (fixed differently, see the frontmatter): a note whose chain fails to read carries its covered and read records from the last recorded tick and is not listed. The held set neither gains nor loses it. The D8 test gains a row for a one-tick chain-read failure.
- F6: each recorded tick also records the notes it read, meaning every open note under the dobby's worktree whose chain read, whatever its labels. The third held rule keys on that read set, and a note the last tick never read is fresh. The D8 test gains a row for a note read after a later-dated tick.
- F7: D7 says the triage post goes only to the dobby's own worktree's orch. While that orch is not live the post fails, it never walks to an ancestor, and the notes stay fresh. The D6, D7 test gains a row for a down beam orch.
- F8: in D9, Releasing every other note now takes covered notes the dobby holds, by today's beam.triage_wait_h age rule. In D7, at `full` that sweep takes held notes; below `full` they wait for the operator, as every note below `full` does today.
- F9: D2 names the beam-module reinterpretation, a separate one on the profiles module, and a once-per-machine carry of local beam.yaml files. The D1, D2 criterion includes a machine-local beam.yaml.
- F10: triage_types is one comma-separated string, such as `bug,enhancement`, parsed by one helper in `dobbyengine`, with template `bug`. The D6 example and rationale are updated to match.
- F11: an unread level reads the most restrictive column of each row: `full` for the two `held` accept rows and `off` for every other row. The D3 criterion checks this.
- F14: D6 says a listed note's module labels leave out every type label its triage_types names.
- F15: D1 and the D10 halts line add "bar a motif run's Sketch".
- F16: the `immediate` bound in D8 is now the longer of `idleCeiling` and `notice_probe_s` after the note reaches its board. The gap bound is named `triageGapBound` where D8 first uses it.
- F17: the D1, D2 criterion says the hub-wide rewrite mails once and the local carry mails once per machine.
- F18: the D1, D2 and D4 criteria now name their test tiers.
- F19: the D10 rationale says "adds two terms and widens one".

## Self-check

- fix-claims: no findings.
- fix-consistency 1, MEDIUM, D6 let the hub orch set triage_types: fixed. D6 now says the operator sets it.
- fix-consistency 2, MEDIUM, the Bound read as a Go guarantee: fixed. The Bound now says the role text holds the orch to it and no Go refusal enforces it, per Scope.
- fix-consistency 3, LOW, the "operator cell at full" sentence dropped "holds the run": fixed. The wording is restored.
- fix-consistency 4, LOW, the D4 criterion said an unread level refuses every accept: fixed. It now names the accept over an open BLOCKING finding or a red gate.
- fix-consistency 5, LOW, the fresh sentence named only the gap rule: fixed. It now names the gap rule and the first triage.
- fix-consistency 6, LOW, the Constraints line still described one reinterpretation: fixed. It now names both reinterpretations and the local carry.
- fix-proposal MEDIUM, F1's split contradicted D6: merged with fix-consistency 1 and fixed there.
- fix-proposal MEDIUM, the read set did not say which notes it holds: fixed. It now holds every open note under the dobby's worktree, whatever its labels.
- fix-proposal LOW, "neither listed nor held" could drop a held note: fixed. The held set neither gains nor loses the note (see F5).
- fix-way-forward MEDIUM, a `held` run at `full` had no way forward: fixed differently. The `held` verdict now says the orch posts its `[operator] held` line, which brings the operator to the run, as `contracts/orchrole/role-autonomy.md:246-247` has it today. The orch is not let lower a level, since that write stays the operator's under F1.
- fix-way-forward LOW, D6 named a hub-orch step the triage-key row forbids: merged with fix-consistency 1 and fixed there.

## Disputed

None.

## Deferred

None.

## Rulings

None.
