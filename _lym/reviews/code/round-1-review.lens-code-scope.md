```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to a goal point in the board entry.

**Per change: the decision it traces to**

- **C1** — `raddle-template-agent.md`, the bullet that now opens "File as few parts as the work allows": traces to G1, `raddle-fewer-larger-parts`. That goal asks for merging parts that change the same packages or run in series, splitting only for parallel work on different packages or past the bound, and a reason in each part's `cost_line` for why its split stands.
- **C2** — the stencil's cut-choice bullet, which now reads "Of the cuts with the fewest parts", and the dropped "Never add a part to gain concurrency" line: G1.
- **C3** — the stencil's "Check every task an open risk of the record names…" bullet: G2a (an open risk on an unlanded task becomes a `depends_on` edge) and G2b (a risk whose tasks have all landed is settled and listed apart).
- **C4** — the stencil's line 28, which now says "every open risk that is not settled": forced by C3/G2b.
- **C5** — the stencil's darn profile bullet, "`light`, `solid` only when it risks data", with the reason named in the text and a bundling part split instead: G3a and G3b, `raddle-sketch-darn-light`.
- **C6** — `loom-rubric-raddle-review.md`:
  - The "split files as few parts" bullet and its `design` class line trace to G1. The edit is also forced, because the old "part count is what the work gives" rule contradicts the new stencil.
  - The profile bullet traces to G3a and G3b. It is forced, because the old "`solid` needs … a wide change or a bundle" contradicts the stencil.
  - The new "An open risk on unlanded work is a dependency" bullet and the gone-task `settled_risks` line trace to G2a and G2b. The rubric now judges what the stencil asks.
- **C7** — `raddleparser`: `SettledRisk` and `Proposal.SettledRisks`, the `coverage` exemption, the `settledRisks` and `openWork` functions, the `CheckRiskSettledInvalid` constant, `backtickSpanPattern` and the `doc.go` lines: G2b ("The risk-uncarried check passes a settled risk, and the proposal lists it apart").
- **C8** — `raddle-proposal-spec.md`, the `settled_risks` key and the `risk-uncarried` and `risk-settled-invalid` lines: forced by C7, since the spec documents the proposal format and its checks.
- **C9** — `check_test.go` and `fixture_test.go`, the settled-risk rows and the `done-task` fixture: forced by C7.
- **C10** — `internal/lenses/template.yaml`, the `coverage`, `code-tests`, `test-gaps` and `guard-reach` lenses: G4, `lenses-broad-tests`.
- **C11** — `internal/lenses/sets/{go,python,csharp}.yaml`, `test-gaps`: G4. The entry says "`test-gaps` … lean the same way", and these language layers override that lens's text, so they are forced by C10.
- **C12** — `internal/lenses/config_test.go`, the pinned `coverage` and `code-tests` sentences: G4, which names this file outright.
- **C13** — commit `ebd5b230e`, the comment line breaks in `raddleparser` and the reopened-task row with its `board_checked` addition: forced by C7 and C9.

**Per decision: the changes that build it**

- **G1** (fewer, larger parts, with a stated reason per split): C1, C2, C6.
- **G2a** (an open risk on an unlanded task becomes `depends_on`): C3, C6.
- **G2b** (check risks against the board and main; `risk-uncarried` passes a settled risk; the proposal lists it apart): C3, C4, C6, C7, C8, C9, C13.
- **G3a** (a darn part is `light`, and `solid` only for data risk, said in the text around the table): C5, C6.
- **G3b** (a part bundling unrelated changes is split, not raised to `solid`): C5, C6.
- **G3c** ("A darn task made from a plain note keeps its two rounds"): no change, and none is needed. It names behaviour that stays as it is, and raddle never files from a plain note, so nothing in the diff has to build it.
- **G4** (the lenses stop asking for a test row per branch, and the pinned sentences are updated): C10, C11, C12.
- **`Added after Discussion` entries:** none in the record.

**Findings:** none.

- Every change traces to a goal point or is forced by a traced change.
- Every goal point that asks for a change has one building it.
- No `Pattern-Departure:` trailer is needed.
- One note, not a finding: the first entry's "Seen" says raddle "filed straight away, with no wait for the operator's approval". Its "Idea" does not ask for a change there, so the diff owes nothing on it.

No throwaway repository was created. Tool calls: none; the inherited context held everything the procedure needed.
