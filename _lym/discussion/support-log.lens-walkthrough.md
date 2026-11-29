```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case and checked the end state against the decision's stated purpose.

**Findings**

1. BLOCKING — D1. The rule never counts a tapestry dependency, and the case the task exists for is all tapestry.
   - Case: A is `fabric-core-merge-landing`, with recipe tapestry and status `running · Webster`. B is `fabric-core-pull-replay`, also tapestry.
   - D1 asks that A's recipe rows hold a Plan-Write row, and that its status producer sit after the `approve_seam: plan` row.
   - Tapestry's own rows are only the Motif and Jacquard block rows. Plan-Write, Plan-Bouncer and Webster belong to the nested jacquard recipe.
   - So A never counts as planned, and B never plans ahead. The purpose fails for the project the body names.
   - Fix: walk block rows into the recipe they run, both for the Plan-Write test and for placing the status producer.
   - Evidence: `lym board get` shows both slugs as `"recipe":"tapestry"`. The first exploration report lists tapestry as two block rows.

2. BLOCKING — D6. `Parked` cannot be derived from "a yielded DependencyAwait row", because a yield persists nothing.
   - Case: B's Dependency-Await yields while A is unlanded.
   - `shedengine` returns `RunYielded`, persists nothing, and leaves the run at the same row, still running.
   - So `pairteardown.ReadRun` sees a running run at Dependency-Await. That is the same reading as the first call before the check, so `runfsm.Judge` cannot tell parked from running.
   - D6's slot exemption and session close then never fire.
   - Fix: a persisted park fact that `ReadRun` reads. That could be a park mark in the plan-ahead record, or a shed state; it must not be the yield.
   - Evidence: `internal/shedengine/doc.go:21` ("Shed persists nothing, and Run returns RunYielded"), `shed.go:94` and `run.go:512`.

3. MEDIUM — D3 and D5. On the wait path, Dependency-Await merges, re-captures and runs the fixer a second time.
   - Case: the verdict is `wait`. Ahead-Await parks, A lands, and Ahead-Await merges and clears `ahead_of`.
   - D3 never marks the plan-ahead record merged. Step 7, which does that, belongs to D5 alone.
   - At Dependency-Await, step 1 then finds a record whose dependencies are not marked merged. Step 2 passes, since the dependencies have landed.
   - Step 3 merges again, step 4 re-captures the baseline again, and step 5 runs the re-align fixer on a plan written from landed code.
   - This contradicts D3's "no re-align fixer runs".
   - Fix: D3 also marks the record merged, or Dependency-Await passes when the verdict is `wait`.

4. MEDIUM — D4, D5 and D7. Spelling what A creates as A's `plan:` handle leaves B's cards unresolvable after the merge, and no step rewrites them.
   - Case: A creates `plan:internal/x#Foo`, B's Edit card cites it, and A lands `Foo` as planned.
   - Plan spec: Edit targets are glyphs, and `plan:` handles appear on Create and Rename-new sides.
   - After the merge, step 6 re-runs the gate with the exemption off. B's card still carries the `plan:` spelling, which is no glyph that resolves.
   - D7's fixer edits no card, and it records nothing when A kept to its plan. So the run ends Stuck in the very case meant to be cheap.
   - Fix: B spells A's created symbol as the plain glyph `internal/x#Foo`. The exemption matches it against A's Create unit and member, and after the merge it resolves with no edit.

5. MEDIUM — D5. Step 6 re-runs the gate before the amendment route, so a card A's change broke halts the run instead of reaching Plan-Burler-Fix.
   - Case: the fixer records an `--amends-plan` entry because A renamed `Foo`. B's card still names `Foo`.
   - Step 6 reports `path-missing` and the row is Stuck, before the route to Plan-Burler-Review.
   - That route exists to fix exactly such a card.
   - Fix: when an amendment is recorded, skip step 6 and route the run. Plan-Burler-Fix's own plan gate checks the merged tree.

6. MEDIUM — D7. The fixer's input "from that dependency's snapshot tip to its landing" diffs the wrong branch.
   - D2's snapshot source tip is a records-branch tip, so it can bound no code diff.
   - Fix: read A's code change from the merge record, between the parent tip before the merge and the merged tip, or from A's landing commit on the parent.

7. LOW — D7. The cap is checked after the fixer has already appended its `lym loom decision add` entries.
   - So the Stuck hands the parent a record that already holds every over-cap entry.
   - State that the parent folds or withdraws them, or have the fixer count before it records.

8. LOW — D2. After a yield on an owed push, the record names no re-call.
   - A yielded run "stays at the same row, still running", and nothing says who steps it again or when.
   - It keeps its slot meanwhile.

**Decisions walked**

| Decision | Case | Purpose met? |
|---|---|---|
| D1 | tapestry A at Webster, tapestry B | No (finding 1) |
| D2 | A approved, push owed | Yes, apart from the re-call gap (finding 8) |
| D3 | `wait` verdict, A lands | Partly (finding 3) |
| D4 | B edits A's created `Foo` | No (finding 4) |
| D5 | A lands as planned; then A renames `Foo` | No (findings 4, 5) |
| D6 | B yields at Dependency-Await | No (finding 2) |
| D7 | A changes a signature | Partly (findings 6, 7) |
| D8 | C depends on B while B holds `ahead_of` | Yes. During B's re-review after an amendment, B's status is before the approve row, so C stays held. |
| D9 | B parked | Yes, once finding 2 gives a persisted park state to tell parked from running |
| D10 | Adding the glossary line | Yes |

**Tool calls**

- `lym board get` on two fabric-core slugs, plus a grep of `shedengine` and `sheddriver` for yield handling. My context lacked the chain tasks' recipe and whether a yield persists anything.
