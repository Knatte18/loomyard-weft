```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked every pair of decisions that act on the same state, then checked each acceptance criterion and constraint against the decisions it touches.

**Findings**

1. **MEDIUM — D1 × D6: a failed hand-on can lose notes, despite D6's bound.**
   - D1 moves the line's new notes into the seen set as soon as the agent starts.
   - Today a note enters seen only once its line posts, and a failed post leaves it fresh. The orch not being live is one such failure (`hubTriageDeps` refuses the post then).
   - D6 retries a failed hand-on "as a piecer's owed line is". The piecer's owed-line retries are bounded by `piecerPostAttempts`.
   - Once those attempts run out, the notes stay in seen and no line lists them as new again. Only the due listing after `beam.triage_wait_h`, or the orch's sweep, picks them up. That contradicts D6's bound "no line at `full` is dropped".
   - Fix: either keep the notes fresh until the conclusion settles or the hand-on posts, or make the hand-on retry unbounded. State which in D1 and D6.

2. **MEDIUM — D4 × D5: the guard as written refuses D4's merge.**
   - D4's bundle merges the other notes into the kept note. `lym board merge` upserts the kept note in the same write, and that upsert changes its body or labels while it is still a note.
   - D5 allows a body or labels change only on "that task", after the promote. It does not allow one on a listed note that is still a note.
   - Under the net-change judgment, the merge write's edit to the kept note is "every other change", so the guard refuses it. Every bundle would fail.
   - Fix: D5 lets the strand change the body and labels of the listed note a merge keeps.

3. **LOW — D4 × D6: a hand-on re-lists notes the agent just skipped.**
   - On escalate, D6 re-renders the line "over the listed notes still notes".
   - A note the agent set `triage_skip` on is still a note, so the orch receives it again, against the operator's aim that a "not now" note is not assessed twice.
   - Fix: also leave out the listed notes that now carry `triage_skip`.

4. **LOW — D6 × D7: the settle line's prefix sits close to `[dobby triage]`.**
   - D6's settle line opens `[dobby triage agent]`, and D7 has the orch at `full` take a `[dobby triage]` line only as a hand-on.
   - The prefixes differ only after "triage", which invites the orch to misread one as the other.
   - D7's `role-triage.md` change names only hand-on lines and does not mention the settle line.
   - Fix: give the settle line a distinct name such as `[dobby triage-agent]` or `[dobby triaged]`, and name it in D7.

**Pairs checked**

| Pair | Result |
|---|---|
| D1 × D3: the start is gated on the `triage-agent-start` row | held |
| D1 × D2: the 20-minute deadline under the one-agent invariant (later lines wait at most one deadline) | held |
| D1 × D5: one triage record per dobby under the one-agent invariant | held |
| D1 × D6: seen marking at start against a failed hand-on | broken (finding 1) |
| D1 × D6: restart; the in-flight agent and its record persist in state | held |
| D3 × D6: the hand-on line's ask, read from `darn-from-triage` (still `orch` at `full`) | held |
| D3 × D5: the darn row's release limit (no project or a done project) against the guard's release rule | held |
| D3 × D5: the skip row against the guard's `triage_skip` rule | held |
| D4 × D5: merge | broken (finding 2) |
| D4 × D5: promote with darn and light or solid | held |
| D4 × D5: `depends_on` and the project choice | held |
| D4 × D5: refusing a promote of an `outsider_text` entry | held |
| D4 × D5: release only outside a live project | held |
| D4 × D5: the skip reason's form (the guard asks only non-empty) | held |
| D4 × D6: an escalate after some releases; released notes are tasks, so the re-render leaves them out | held |
| D4 × D6: skipped notes in the re-render | broken (finding 3) |
| D5 × D6: the record is removed after the strand stops, so a late write is refused | held |
| D5 × `checkTaskCreation` pass × open risk (the orch takes a note first, or the agent does) | held |
| D2 × D6: the `triage` role and its importance in `hubevents` | held |
| D6 × D7: settle-line naming | weak (finding 4) |
| D7 × D3: the seat row against the start row | held |
| D8 × D2 and D6: term against role name | held |

**Acceptance criteria and constraints**

- Every decision D1 to D8 appears in a criterion.
- The guard table test does not name a merge that edits the kept note, so finding 2 would go uncaught. Add that case to the same broad test.
- The dobby test does not cover a hand-on post that fails past its attempts (finding 1).
- The constraints from `PATTERN-lym-files`, `PATTERN-tolerant-records` and `PATTERN-autonomy-table` are consistent with D1, D3 and D5.

Tool calls: none. My context held everything this lens needed.
