```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the diff forces outside its own lines, judged against "Stencil wording", "The repository's own rules", "Declared PATTERN changes landed" and "Commit messages and departures". It produced two findings: one MEDIUM, one LOW.

**Affected set per change, covered or not**

- **`cost_line` must state `&lt;N&gt; changed lines`; new checks `cost-line-sum` and `darn-over-size`.**
  - Covered: the spec's part field text and the check list (`contracts/specs/raddle-proposal-spec.md`).
  - Covered: the spec's example. Its cost line says 120, and its one package has size 120 (spec:159).
  - Covered: the stencil's size passage and `cost_line` rule (`raddle-template-agent.md`).
  - Covered: the test proposals in `raddleparser/fixture_test.go`, `loomshed/raddlecheck_test.go` and `loomcli/raddleverbs_test.go`, and the `SlugFiledTwice` row.
  - No other `CostLine` or `cost_line` user in the repository's Go code or stencils. `raddle-split-quality.md` and `raddle-stencil-tune.md` mention cost lines only as history.
  - Not covered: proposals already approved on disk when this lands. See finding 2.
- **`criterion-cut` / `risk-cut`, and `SectionBullets` reading an indented paragraph after a blank line.**
  - Callers of `SectionBullets`: `check.go` `coverage` (:205) and `settledRisks` (:260), and `requireBullets` (partsplice.go:217), which validates the splice. All read the bullet the same way the check does.
  - Covered: `renderBullets`, its only caller being `SplicePart` (:145-146), and the splice test.
  - Covered: the stencil's "whole bullet" sentence and the spec's list entry.
- **`depends-landed` / `depends-missing` and `BoardEntry.Paths`.**
  - Covered: the spec's entries and the line saying Raddle-File skips both checks; the `BoardContext` doc; `raddleparser/doc.go`.
  - Covered: `raddleBoardContext` fills `Paths`. `loomshed/raddlefile.go`'s in-write board context (raddlefile.go:441) builds entries without `Paths`, which is consistent because it sets `Filing: true` and runs only `RecheckBoard`.
  - Covered: the stencil's dependency passage.
  - Wrong: the stencil drops a rule the entry did not ask to change. See finding 1.
- **`Board.MergeTasks` refuses a merge that loses a decision id.**
  - Caller: `boardcli/cli.go:1273`, the only production caller.
  - Docs: `boardengine/doc.go` and the `Board.MergeTasks` doc comment are updated.
  - The `upsert --record-file` the refusal names exists (`boardcli/recordfile.go`, documented in the board skill at SKILL.md:119).
  - Not touched, and needs nothing: the board skill's merge section and the orch triage and autonomy roles (role-triage.md:43, role-autonomy.md:171). They merge notes, which no Sketch filed, and nothing in the repository lists merge refusals.
  - `boardengine` now imports `discussionparser`, as PATTERN-sole-parsers requires for reading decision ids.
- **Research doc.** The report's preamble and its index entry are updated together, as PATTERN-research-preamble requires.
- **Declared PATTERN changes:** the directive declares none, so none are owed.
- **Commit messages:** none of the five commits carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and none needs one. The fixture `CostLine` edits fill in a value the new rule requires; they loosen no existing assertion.

**Findings**

1. **MEDIUM, scope — `contracts/stencils/raddle/raddle-template-agent.md:86-87`.** The diff drops the rule "and tell the operator which and why" from the passage on leaving an edge out. The replacement says only to name the slug in the part's `cost_line`. The board entry asks for checks; it does not ask to stop telling the operator about an edge left out, so this is a dropped rule under "Stencil wording". Evidence: diff piece 002, lines 20-25, where `-  or when the other task removes what the part builds on, and tell the operator which and why.` becomes `+  or when the other task removes what the part builds on.` and nothing restores the operator half.
2. **LOW, consistency — `internal/raddleparser/check.go:88` (`partSizes` runs at filing too) and `contracts/specs/raddle-proposal-spec.md:116-122`.**
   - Raddle-File runs the new `cost-line-sum` and `darn-over-size` checks; only the two edge checks are skipped.
   - A proposal approved before this lands, whose `cost_line` uses one of the old forms, is refused at filing. The summary lists such forms, for example "7.12 hundred lines" (summary.md:39).
   - The refusal's way forward is `raddle-propose` again, which reopens an approval that already passed.
   - Neither the spec nor the change description says what happens to such a proposal.
   - Evidence: `CheckRaddleProposal(check, filing)` runs the full `raddleparser.Check` (loomshed/raddlecheck.go:71), and `partSizes` is not gated on `Filing` (diff 009:221-246).

No throwaway repositories were created.

Tool calls:
1. Searched for `cost_line`/`CostLine` users and for callers of `SectionBullets`/`renderBullets`: the reading had found only the definitions, not every reader.
2. Read the `CostLine` field doc in proposal.go, the `requireBullets` caller, other stencils' line-count wording, and files that mention `board merge`: they sit outside the definitions already read.
3. Read the board merge passages in the board skill and the orch roles: to see whether any doc describes what merge refuses.
4. Read the board skill's merge section and the `--record-file` flag: to confirm the way forward the new refusal names.
5. Read `boardcli/doc.go` for merge and searched for documented merge refusals: to see whether a list of refusals needs the new one.
6. Read the spec's check-list header and the example's package sizes: to check the edited example cost line against its sum.
