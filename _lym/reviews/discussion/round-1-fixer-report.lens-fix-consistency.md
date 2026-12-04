```yaml
lens: fix-consistency
outcome: reported
```

Task: check that this round's edits to the decision record agree with the rows, decisions and criteria around them (fix-consistency lens).

**1. MEDIUM — D6 still lets the hub orch set triage_types (twin of the F1 change)**
- Changed text: the new D3 row "set beam.triage_cadence, beam.triage_types, … | operator | operator | operator" and the Bound line "the four triage keys, which only the operator sets at every level".
- Problem: D6 was not updated to match and still lets the hub orch set the key on its own.
- Evidence: D6 still says "the operator or the hub orch sets loomyard's triage_types, such as `bug,enhancement`, in the prime's beam.yaml". The orch is the actor there, which D3's row now forbids.

**2. MEDIUM — The D3 Bound states a guarantee that Scope rules out enforcing**
- Changed text: "Bound: … which only the operator sets at every level, so no write of the orch raises a level or changes when its own notes reach it."
- Problem: the line reads as a guarantee, but the record gives the orch's writes no Go refusal by level, so only the role text bounds them. The Bound should say so.
- Evidence:
  - Scope lists "Out: Go refusals of the orch's board writes by level."
  - Auto-mode assumptions lists "no Go refusal of the orch's board writes by level (Scope)".
  - A task's `run_settings` is a board write.

**3. LOW — "An `operator` cell at `full`" now gives one behaviour where the rows need two**
- Changed text: "An `operator` cell at `full` is no ask: the orch leaves the entry, as its role text says for each." This dropped "holds the run or".
- Problem: some remaining `operator` cells at `full` are about a run, not an entry, so "leaves the entry" does not describe what the orch does there.
- Evidence: the rows "give a run up with `lym batten cancel`", "approve a raddle split at a split perch" and "end a pull request's review, or land a beam" are all `operator` at `full`.

**4. LOW — The D4 criterion's "an unread level refuses the accept" no longer holds for every accept row**
- Changed text: the D3 unread-level rule, under which the clean accept reads `off`, and the D4 criterion.
- Problem: under the new rule only the two `held` rows refuse on an unread level. The criterion should name those rows.
- Evidence: an unread level makes the clean-accept row read `off`, whose verdict is `operator`. Line 59 says "a verb run on `operator` acts on the operator's word", so that accept is not refused.

**5. LOW — The new sentence after the held rules names only one of the rules that can hold a note**
- Changed text: "A note the last recorded tick did not read at all … is fresh unless the first rule holds it."
- Problem: the first-triage rule can also hold that note, so the sentence should name both.
- Evidence: the held list's second bullet is "at the first triage, every one".

**6. LOW — The Constraints line still describes the old, single-reinterpretation D2**
- Changed text: D2, which now ships two reinterpretations (beam module and profiles module) plus a once-per-machine local carry.
- Problem: the Constraints line was not updated to match.
- Evidence: Constraints still says "PATTERN-config-layers: the rename ships a `configreg.Reinterpretation` applied only by `hubreconcile`'s walk". That is singular, and it omits the local carry, which is not a reinterpretation.

I made no further tool calls, and I created no throwaway repository.
