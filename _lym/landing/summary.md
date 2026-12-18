# Settle five disagreeing agent texts and guard against new copies

Several of the shipped agent texts state one job's rules in more than one place, and some of those copies disagree.
This change settles five plain disagreements where they stand.
It adds a PATTERN entry saying each job's rules live in one shipped text,
and two scans that stop new copies from landing while the copies already there are merged.

## What changes

Five stencil fixes, each made in the text that was out of line:

- **Filing a follow-up as a task.**
  The plan writer, the plan rubric, the darn writer and the sampler now name the exception the Discussion texts and `internal/boardengine` already state:
  a run may create or promote a task on the board of a hub its own hub lists in `creel.sandbox_hubs`.
- **Hub-wide config writes.**
  The darn writer now holds the same limit as the Discussion and plan writers.
  It also says what to do with a refused write: leave the step out and ask the parent to record who applies it, or stop and report it when there is no parent.
- **Quoted figures.**
  The gated darn Step 4 list now has the rule the ungated list already had:
  a figure measured on a case the change alters is measured again or dropped.
- **Learning a tool's behaviour.**
  The cold gate fixer's frame now says to run that one test with `lym gate test --tier` and a filter, and to check that the report shows it ran.
  It uses the same three sentences as the other fixers.
- **The Discussion writer's files.**
  It names three output files, and two later sentences said "two"; they now say "three".

The guard:

- `PATTERN-one-job-text` and its background `pattern/PATTERN-one-job-text.md` state the rule:
  a fragment when only stencils need a job's rules, a `specverb`-printed spec when the orch, a skill or a heddle file needs them too, and never a skill body.
  The background also states how a rubric, a reader-specific note and a pointer relate to the owning text.
  The shared-job clause leaves `PATTERN-stencil-ownership`, and `internal/heddleengine/placement-rules.md` names the fragment as a carrier beside the spec.
- `contracts/stencils/jobtexts_test.go` reads every shipped agent text with its leading comment removed:
  the registered stencils, the orch role and its files, the deployed specs, `internal/heddleengine/board-policy.md` and `plugins/ly/skills/`.
  - `TestJobTexts_NoNewRepeatedLine` counts each line of twelve words or more that two texts hold word for word, ignoring list markers and case, per set of texts.
    It fails when a set shares more lines than `repeatedLineList` records, and when the list lacks a set.
    It also fails when a set shares fewer lines than its entry, or none, so the list can only shrink, the way the file-length ratchet works.
    Codex's engine blocks are left out.
  - `TestJobTexts_JobPhraseOnlyInItsOwner` runs a phrase table, `jobPhraseRows`.
    A row's phrase found outside the text that owns the job fails, and the failure names the owner.
    Its first and only row is the edit rule, which `TestStencils_NoEditRuleRestatement` checked before.
    That test is removed: its check moves here and now also covers the specs, the board policy and the skills.
  - `TestJobTextScans_SyntheticRows` shows that both scans fire on texts that break the rule and stay quiet on texts that keep it.
- `contracts/stencils/jobtexts_list_test.go` holds the starting list: 63 sets of texts, taken from a run of the scan over this branch's texts.
- The study `docs/research/one-instruction-per-job.md` and its index entry record what this change settled.
  The study stays `open`.

## Design decisions

- The five disagreements are fixed by editing each text where it stands, not by merging the copies.
  Rubrics and some other readers load stencils in a way that cannot include a fragment yet,
  so merging waits until every reader can include one.
- The darn writer's new hub-wide config paragraph repeats the plan and Discussion writers' wording line for line.
  That adds sets to the starting list.
  Merging that rule into one fragment later takes them off again.
- The scan starts from the list of today's repeats rather than waiting for the merges, so no new copy can land in the meantime.
- The phrase table starts with only the edit rule.
  Each later change that merges a job's copies adds that job's row.
- `PATTERN.md` has to stay under its headroom line, so the new entry is short.
  `PATTERN-stencil-ownership` and `PATTERN-heddle-instructions` were reworded more tightly too.
  The detail cut from `PATTERN-heddle-instructions` (lym's own instructions live in its code, stencils, specs or heddle's shipped layer) is still stated in that entry's background.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
