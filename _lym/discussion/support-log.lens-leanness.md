```yaml
lens: leanness
outcome: reported
```

Task: leanness review of the `repo-rewrite` decision record, finding content to move or cut and noting anything else seen.

**Findings**

1. **MEDIUM, D8 Rationale: a rejected alternative stands in the decision record.**
   - "Agent definitions are not used. Their `skills` field skips a missing skill…" repeats a line of the support log's `## Rejected alternatives`, and the spec says never to list one here.
   - Cut it to one constraint: worker setup never rests on an agent definition's `skills` field, which skips a missing skill silently.

2. **MEDIUM, D6 and Auto-mode assumptions: a default is credited to the operator that the entry does not give.**
   - D6 says "The first four rows are the operator's defaults."
   - The entry gives defaults for short docstrings, larger docstrings and pure doc files, so three rows. `doc_large` on `opus[medium]` comes from the operator's "up to Opus on large doc files", which is a possible choice and not a default.
   - Context targets for docs and the 5-line split are also the writer's.
   - Fix the sentence, and add `doc_large` to the assumptions.

3. **MEDIUM, D20: the last paragraph before the rationale is deliberation and leaves a glossary conflict open.**
   - "The farm line's ban on 'worker' stands for the farm; a rewrite's worker is named in the **block** line" gives the plan writer no edit to make.
   - The record uses "worker" and "checker" as role names throughout, D4 included, and neither gets a glossary line.
   - Replace the paragraph with a **worker** line, or drop it.

4. **MEDIUM, D14 and D13: `verdict` has two jobs, and the wave form is undefined.**
   - D13's `verdict <area>` computes from reports, while D14's `verdict --wave` records a gate as green on the coordinator's word.
   - D14 states no bound for the second, although it opens a routing edge. The rubric's attack-surface question makes that a finding.
   - Have lym read the gate's own result, or state the bound.

5. **LOW, D2: a sentence joins two unrelated things.**
   - "It refuses a slug the board holds, and a `text` campaign on a hub with no comment kind (D11) still covers doc files."
   - The second half is a fact about D11's `none` row. Move it there.

6. **LOW, D10 Rationale and D16 Rationale: narrative that no plan step needs.**
   - "One commit per block makes each block visible and resumable, and the landing squashes them" and "a landing in a quiet hub is the kinder default" change nothing the plan writer does.
   - Keep the facts: one committer because of git's index lock, and two conflict attempts at a landing.

7. **LOW, D12 Rationale: budget history.**
   - "The earlier run took almost 20% of a weekly budget" is history that belongs in the support log.
   - The requirement it supports, a projection shown before approval, already stands in the Decision.

8. **LOW, Constraints: several bullets only restate a PATTERN entry.**
   - `PATTERN-tolerant-records` ("state files keep unknown keys"), `PATTERN-refusal-way-forward` and `PATTERN-reed-panes` add nothing specific to this design.
   - Keep the bullets that carry a design fact, such as language-table, engine-parity, config-layers, and stencil-ownership with its subagent exception.

9. **LOW, Constraints: the `lym shuttle await-forks` bullet explains a non-use.**
   - The usable part is that a lead learns of a worker's end from Claude Code's completion message.
   - Fold that into D4 or D10 and cut the rest.

10. **LOW, Open risks: two of the three entries are already settled.**
    - Haiku's weakness is handled by D12 and `set`, and usage limits by D15. Each entry names its own answer.
    - Only the conflict risk for runs already past their waiting rows remains open. Cut the other two, or move them to the support log.

11. **LOW, Notes for the plan writer: the third bullet overlaps the constraints and `relevant.md`.**
    - Subagent transcript reading is named under `PATTERN-shuttle-provider-seam` and in the relevant list.
    - Keep only "effort and peak context are the missing reads", moved to that constraint.

**Noticed outside the lens**

12. **MEDIUM, D9: the peak bound cannot hold as stated for the pilot's first blocks.**
    - The 1.35 figure divides the whole peak (269,342) by 200 KB, while D9 defines growth as peak minus start.
    - With 20,000 added on top, the fallback overestimates and yields smaller blocks. That is safe, but the Rationale should say the start context is counted twice on purpose, or the number should be corrected to about 1.25.

13. **LOW, D5: "files the code embeds or reads as prompts" names no mechanism.**
    - Embedded files can be found from embed directives in Go only. "Reads as prompts" needs judgment, but D5 has `start`, a Go verb, do it.
    - State what `start` detects, and leave the rest to the coordinator and the operator.

**Kept after the completeness test**
- D11's table, D7's anchor rule, D10's ordered checks, D15's trailer rule, all Bound lines and the measured figures in D6 and D18: each carries a requirement or its evidence.
- `## Rejected alternatives` in the support log holds nothing the decision record lacks and needs.

**Tool calls:** none.
