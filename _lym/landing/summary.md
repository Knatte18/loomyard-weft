# Settle five disagreements in agent texts and guard against new copies

Several shipped agent texts state one job's rules in more than one place, and some of those copies disagree.
This change fixes five plain disagreements where they stand (rows 1, 2, 3, 7 and 11 of the first table in `docs/research/one-instruction-per-job.md`).
It also adds a PATTERN entry saying each job's rules live in one shipped text,
and two scans that catch some kinds of new copy while the existing ones await merging.

## What changes

The five fixes:

- **Filing a follow-up as a task.**
  The plan writer, the plan rubric, the darn writer and the sampler now name the exception the Discussion texts and `internal/boardengine` already state:
  a run may create or promote a task on the board of a hub its own hub lists in `creel.sandbox_hubs`.
- **Hub-wide config writes.**
  The darn writer now states the same limit as the Discussion and plan writers,
  and says to leave a refused write out of the run.
- **Quoted figures.**
  The gated darn Step 4 list gains the rule the ungated one had:
  a figure measured on a case the change alters is measured again or dropped.
- **Learning a tool's behaviour.**
  The cold gate fixer's frame now says to run that one test through `lym gate test --tier` with a filter, and to check that the report shows it ran.
- **The Discussion writer's files.**
  It names three output files, and two later sentences that said "two" now say "three".

The guard:

- `PATTERN-one-job-text`, with its background `pattern/PATTERN-one-job-text.md`, states the rule:
  a fragment when only stencils need a job's rules, a `specverb`-printed spec when the orch, a skill or a heddle file needs them too, and never a skill body.
  The shared-job clause leaves `PATTERN-stencil-ownership`,
  and the carrier lists in `internal/heddleengine/placement-rules.md` and `PATTERN-heddle-instructions` now name the fragment.
- `contracts/stencils/jobtexts_test.go` reads every shipped agent text with its leading comment removed:
  the registered stencils, the orch role and its files, the deployed specs, the board policy and the shipped skills.
  - `TestJobTexts_NoNewRepeatedLine` counts, per set of texts, the longer lines they hold word for word, ignoring list markers and case.
    It fails when a set differs from its entry in `repeatedLineList`, in either direction, or has no entry.
    Codex's engine blocks are left out.
  - `TestJobTexts_JobPhraseOnlyInItsOwner` fails when a phrase from the `jobPhraseRows` table appears outside the text that owns the job.
    Its one row is the edit rule.
    It replaces `TestStencils_NoEditRuleRestatement` and also covers the specs, the board policy and the skills.
  - `TestJobTextScans_SyntheticRows` shows that both scans fire on texts that break the rule and pass texts that keep it.
- `contracts/stencils/jobtexts_list_test.go` holds the starting list of repeats.
- The scans have limits that review has to cover:
  a rule retold in new words that avoid the table's phrases passes both, and a copied line under `repeatedLineMinWords` words passes the line scan.
  Neither scan reads instruction text held in a Go string or a hub's own edited copy of a stencil.
- The study and its index entry record what is settled; the study stays `open`.

## Design decisions

- The disagreements are fixed by editing each text in place; merging the copies is left to later changes.
- The darn writer's new hub-wide config paragraph repeats the plan and Discussion writers' lines, which the starting list records.
  Merging that rule into one fragment takes them off again.
- The line scan starts from today's repeats instead of waiting for the merges, so it applies in the meantime.
- Each later change that merges a job's copies adds that job's row to the phrase table.
- `PATTERN.md` has to stay under its headroom line, so the new entry is short
  and the `PATTERN-stencil-ownership` and `PATTERN-heddle-instructions` lines are tighter.

## To check by hand

- `repeatedLineList` is meant only to shrink, but a change that raises an entry or adds one passes the scan.
  Check that the `Bound:` bullet in `pattern/PATTERN-one-job-text.md` states this limit clearly enough, since only review holds the list closed.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
