```yaml
lens: code-affected-set
outcome: reported
```

My lens is code-affected-set: what the diff's changes force outside the lines it touches.

**Set per change**

1. **Rank 2, brief rubric.** The Bouncer rows of the arras, darn and sampler recipes switch to the brief. The perch comments in those recipes say "same rubric" across recipes, which stays true. The full rubric's banner, the brief's own banner, `stencils.go`'s registry and doc and `rubric_test.go`'s row are updated. `ReadRubric` fills the brief's one marker, `amendment`. Of the seed and judge templates:
   - The judge template still says the rubric is "for two uses only: writing the focus file, and reading what the finding classes mean". The brief serves both.
   - Both templates say "check against the rubric's `Do not flag` list and its symmetry rule". The brief keeps the `Do not flag` heads; the full Code-Review rubric already had no symmetry rule.
   - `internal/shuttleparity/producers_test.go` uses the full rubric as a stand-in, which is still valid.

   Covered. The review base reaches the seed only through the rubric (`bouncer.go:2010–2015`, `rubric.go:59`); that is the handler's call, outside this lens.

2. **Ranks 4 and 8, pattern directive.**
   - `pattern.go` comments, `pattern/doc.go`, the judge banner, the fixer stencil, the `stencils.go` registry, `pattern_test.go` and `bouncer_judge_test.go` are updated.
   - The judge template's banner names `pattern.RoleJudge`, which is still correct.
   - The gatefix frame's step 2 is reworded. No PATTERN background file describes the judge or the gate fixer inlining the overview: I grepped the `pattern/` files and `PATTERN.md`.

   Covered. One small wrinkle: the cold frame's prose still says "This prompt is deliberately full… no constraints already loaded" (`gatefix-frame-cold.md:16–17`). It does not contradict the new pointer, so it is not a finding.

3. **Ranks 7 and 10, parent directive variants.**
   - `parentdirective/doc.go` and the file header are updated, and so are the parent stencil's banner and the hand-back banner ("output file").
   - The doc comments in `gatefixer/prompt.go` and `shedadapters/bouncer.go` are updated; `seatengine` doc, prompt and table are updated.
   - `PATTERN-stencil-ownership.md`'s "Parent directive" section requires only that a parent directive be rendered, and every variant meets that.
   - The hand-back roles' stencils hold no step that posts to the parent. I checked gatefix, landing conflict, fix-review and the Bouncer seed, judge and verify templates.
   - The other callers of `Directive` are roles outside both rank lists: webster, sampler, intake, describe, tidy, friction, driver, prsession and operatoragent.

   Covered, with one gap: `HandBack`'s own doc comment still reads "a role whose verdict file is its only channel" (`internal/parentdirective/parentdirective.go`, hunk context at line 65). The diff renamed that phrase in the stencil banner and in `doc.go` but not here.

4. **Rank 6, skills.** The `agentconfig` template changes. No doc or test lists the Bouncer roles' skills, and `PATTERN-engine-parity` is untouched, since the change applies to every engine. Covered.

5. **Rank 9, `includeGitInstructions`.** Covered:
   - The field is on `settingsDoc` only; `openSettingsDoc` is separate, so opened sessions are unaffected.
   - The golden adds only that key, in all 16 cases (structural compare).
   - The `claudeengine` doc and the settings test are updated.

6. **Rank 12, darn fragments.**
   - The template banner lists the new optional markers. `DarnTable`'s `Optional`, the stencil registry and the spec test are updated.
   - The `wireDarn` table builder now reads the board's entry labels on every build, Preflight's `PreflightStencils` included. The loomcli fixture gains the board config to match.
   - Covered except two items:
     - `hubLocation`'s doc comment (`hubfixture_helper_test.go:85–88`) still lists what it seeds without the board config.
     - Preflight's `preflightTableError` (`darnwiring.go`) adds the way forward "fix the config or model spec it names" to every build error. That now includes the new board-read failure ("the darn writer's prompt needs the entry's labels: …"), where that way forward is wrong.

7. **Study outcome.** The report preamble uses `status: acted-on`, which `PATTERN-research-preamble` allows. The `README` index outcome opens without a status word, as the background requires for `acted-on`, and agrees with the report. Covered.

8. **Commit messages.** The range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. No departure is claimed, and the answer key fixes no bug. Covered.

**Findings**

- **LOW · design · `internal/loomcli/darnwiring.go` (`wireDarn` darnTable closure, ~line 352; `preflightTableError`).** The new board-label read runs inside the table build that Preflight calls. A failed read there halts the run with "way forward: fix the config or model spec it names", which names nothing that fixes a board read. When the read fails at spawn, the error carries no way forward at all, against `PATTERN-refusal-way-forward` (`pattern/PATTERN-refusal-way-forward.md:6`). Evidence: `darnwiring.go`, lines 352–355 and the `preflightTableError` body.
- **NIT · consistency · `internal/parentdirective/parentdirective.go` (`HandBack` doc comment, ~line 65).** It still says "a role whose verdict file is its only channel". The diff changed the same phrase to "output file" in `parent-directive-handback.md:1` and `doc.go:25`. Evidence: diff piece 017, hunk context line 65.
- **NIT · consistency · `internal/loomcli/hubfixture_helper_test.go:85–88` (`hubLocation` doc).** The doc lists what the hub is seeded with, but not the board config the diff adds at lines 97–101. Evidence: lines 85–101 of that file.

Tool calls (6):
1. Grepped for `pattern_overview`, overview-inlining wording and `RoleImplementer`, and for parent-directive variants, across `gatefixer`, `shedadapters`, `pattern/`, specs, stencils and package docs: to find docs describing the changed directives, which the manifest did not cover.
2. Grepped for the Bouncer roles' skill lists, the gatefix pattern mentions and `git status` / `includeGitInstructions` mentions: to find readers of the rank 6 and rank 9 changes.
3. Grepped the PATTERN backgrounds for overview, judge and gate-fixer claims, and read the gatefix frame banner: to check the rule documents and the frame around the changed step.
4. Grepped `PATTERN-gate-slot`'s "Gate fixer" section and `PATTERN-stencil-ownership`'s parent-directive lines: to read rules on the fixer prompt and the parent directive.
5. Read `PATTERN-stencil-ownership.md` lines 64–90: the parent-directive rule text, which the manifest lacked.
6. Grepped the `agentconfig` and `claudeengine` docs and the parity and ownership backgrounds for statements about roles that load no skill: readers of the rank 6 change.

I created no throwaway repositories.
