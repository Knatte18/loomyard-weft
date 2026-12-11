```yaml
lens: leanness
outcome: reported
```

Task: a leanness review of the decision record and support log, looking for content to move or cut.

1. LOW. Notes for the plan writer: cut the section. Both bullets repeat `relevant.md`, which already lists `tidy.go` (`tidyStep`, `spawnTidy`, `settleTidy`), `reflect.go` (covered-notes record) and `arm.go` (`reopenWindow`, `pastOpenWindow`). Cutting it loses nothing, because the plan writer reads `relevant.md`.

2. LOW. D6 Rationale and D7 Rationale make the same slot-overlap argument twice. D6 explains that the slot frees at `Finalize`'s landing status write and that the overlap shrinks to one batten pass. D7 repeats "an overlap that `Close-Window` already bounds to a batten pass". Keep the fact in D6 and have D7 refer to D6.

3. LOW. Scope "Out" repeats D7. The first two Out bullets only point to D7, which states the same calls. Either keep the bullets and cut D7's decision sentence, or drop the bullets. The cancelled-run and standalone Out bullets carry content of their own and stay.

4. LOW. Several Constraints bullets restate PATTERN compliance and add no requirement:
   - `PATTERN-child-processes`/`PATTERN-shuttle-provider-seam` repeats D4's "starts through the dobby's agent shuttle".
   - `PATTERN-reed-panes` repeats D6's Bound.
   - `PATTERN-shed-recipe-registry` repeats D6's first paragraph.
   - "No hub-wide config module changes" is a check result, not a constraint.

   Under the completeness-before-leanness test, each point already lives in a decision, so cutting is safe. Keep the `PATTERN-run-records`, `PATTERN-lym-files` and `PATTERN-cwd-resolution` bullets: they carry the background rewording and the told-geometry wiring, which the plan needs.

5. LOW. Auto-mode assumptions, third bullet: "The reflection posts nothing to the orch" restates D4. Its reasoning (today's reflection posts nothing) belongs in the support log, and the ledger's Q9 already has it.

6. LOW. Goal, last sentence: "Runs in flight … still resume and end" repeats D1's Rationale. It is acceptable as a goal point, but it is the same claim twice.

7. LOW. In Acceptance criteria, the bullet "Review: no `Close-IDE` row and no change to `dobbyengine`'s slot count (D7)" only checks that nothing was added. It is kept only because the id-coverage check needs it. To make it carry weight, rephrase it to check that D7's reason is stated in `internal/battenshed/doc.go`.

8. LOW (consistency, not leanness). The record uses "slot" and "place" for the same thing; D6 and D7 say "slot". The glossary's word is "run place" (see the parked-run line), so use "run place" throughout.

9. LOW (wording). In D1, "files a board note titled to drop the stub row" is unclear. Say that it files a board note asking to drop the stub row.

Nothing is BLOCKING. Every decision's requirement content belongs in the record, and none of the support-log deliberation leaked into Decisions.

Tool calls: none.
