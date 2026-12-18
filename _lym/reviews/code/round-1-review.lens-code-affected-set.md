```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find what reads or describes it and report any member the diff leaves wrong.

**Per change, the set found:**
- **`PATTERN.md`: `PATTERN-stencil-ownership` loses its shared-job clause, `PATTERN-one-job-text` is added, `PATTERN-heddle-instructions` is shortened.**
  - `pattern/PATTERN-stencil-ownership.md` drops "Shared job texts". Covered.
  - `pattern/PATTERN-one-job-text.md` is new and linked from `PATTERN.md:59`. Covered.
  - `pattern/PATTERN-heddle-instructions.md` still states the detail cut from the overview line ("Lym instructions in code" section). Covered.
  - The same file's "Placing an instruction" carrier list, at `pattern/PATTERN-heddle-instructions.md:72`, still lists only the spec as the shared carrier and lacks the fragment. Not covered (F1).
- **`internal/heddleengine/placement-rules.md` gains the fragment as a carrier.** It matches `pattern/PATTERN-one-job-text.md:9-13`. Covered. The heddle background's carrier list does not match it (F1).
- **`TestStencils_NoEditRuleRestatement` and `editRuleSentences` are removed and moved into `jobPhraseRows` and `jobPhraseSentences`.**
  - The `parentdirective_test.go` header is updated, and its unused imports are dropped.
  - `editRulePhrases` (`contracts/stencils/stencils.go:1436`) is still used.
  - Outside `docs/` (searched excluding `.lym`, `_lym`, `.scratch`), no file names the old test.
  - The `docs/research` measurement records and the study's mention at line 465 are dated records. Not wrong.
  - The synthetic rows moved into `TestJobTextScans_SyntheticRows` with exact equality, which is no looser. Covered.
- **The `PATTERN-stencil-ownership` background's Edit directive section ("A test enforces the edit rule")** is still true, since the phrase-table row enforces it. Covered.
- **Row 1 (sandbox-hub exception).**
  - Updated: the plan writer, the plan rubric, the darn writer and the sampler.
  - Already consistent: the Discussion writer and its rubric.
  - `loom-rubric-code-review` holds no follow-up ban (grep found none), and `plugins/ly/skills/board/SKILL.md:249` states no ban to reconcile.
  - Covered.
- **Row 2 (hub-wide config in darn).** The new text is word for word what `loom-template-plan.md:57-61` says. The refused-write route matches the darn template's own decision-add route. Covered.
- **Row 3 (gated darn figure rule).** One more line shared by the darn pair is consistent with the list's darn-pair count of 36, against the study's 35. Covered.
- **Row 7 (cold gatefix frame).** The two sentences are now identical to the burler, landing, weaver, webster and webster-fork copies. Covered.
- **Row 11 (Discussion writer: "two" → "three").** Both occurrences are changed. Covered.
- **The study's preamble and its `docs/research/README.md` index entry.** Both outcomes are updated identically, per `PATTERN-research-preamble`. Covered.
- **Declared PATTERN changes.** This round's directive declares none, so nothing to check.
- **Commit messages.** Both match the diff. No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers are needed: no check was loosened, and this is no bug fix.

**Findings:**

**F1**
- severity: LOW
- class: consistency
- location: `pattern/PATTERN-heddle-instructions.md:72`
- summary: The "Placing an instruction" carrier list still names only "a spec under `contracts/specs` printed by its own verb" for shared rules. The diff made the fragment a carrier in `internal/heddleengine/placement-rules.md:20-23` and `pattern/PATTERN-one-job-text.md:9-13`, but this list was not updated.
- evidence: `pattern/PATTERN-heddle-instructions.md:72` (grep output) compared with `internal/heddleengine/placement-rules.md:20-23` (diff 008).
- fix: add "a fragment the stencils include" to the carrier list.

**Tool calls:**
1. Grep for references to the removed test outside `docs/`, `.lym`, `_lym` and `.scratch`; for the shared-spec carrier wording across `.md` files; and for `PATTERN-one-job-text` references. My context lacked a repo-wide search for these affected readers.

No throwaway repositories created.
