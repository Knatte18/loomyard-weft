```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a Goal point of the board entry.

**Decisions (from the board entry's `## Goal`; the record has no `Added after Discussion` entries)**
- G1 Fix row 1 (follow-up as task, sandbox-hub exception) — built by C1.
- G2 Fix row 2 (hub-wide config limit in the darn writer) — built by C2.
- G3 Fix row 3 (quoted-figure rule in the gated darn text) — built by C3.
- G4 Fix row 7 (cold gate fixer: how to run the one test, and check it ran) — built by C4.
- G5 Fix row 11 (Discussion writer: "two files" → "three") — built by C5.
- G6 Add the PATTERN entry — built by C6.
- G7 Add the repeated-line check with its shrinking list — built by C8.
- G8 Add the phrase table, edit rule as its first row — built by C8, with C9.
- OD1 tmux-tier rule may stand in two places — applies to merging job 3, which is report task 3/5, not task 1. Nothing to land; no finding.
- OD2 Weaver `OK` over unrelated batch failure — row 6, report task 4. Not among rows 1, 2, 3, 7, 11; no finding.
- OD3 orch files lym bug on the board — row 9, report task 5. Not in scope; no finding.
- OD4 72-character title cap in spec and validate-description — row 10, report task 3. Not in scope; no finding. The diff touches neither the spec nor the validator, which is correct for task 1.
- OD5 scan starts from a shrinking list of today's repeats — built by C8 (`jobtexts_list_test.go`, `repeatedLineFailures`).

**Changes**
- C1 sandbox-hub exception added to `darn-template-write.md:112`, `loom-template-plan.md:71`, `loom-rubric-plan-review.md:157` and `sampler-template-agent.md:40`. Traces to G1. All four texts row 1 names are covered.
- C2 hub-wide config paragraph added to `darn-template-write.md:102-108`. Traces to G2.
- C3 figure rule added to `darn-fragment-make-change-gated.md:97`. Traces to G3.
- C4 two sentences in `gatefix-frame-cold.md:39-40`, word for word the same as the other fixers' (`burler-template-fixer.md:41-42`). Traces to G4.
- C5 "two" → "three" twice in `loom-template-discussion.md:183,187`. Traces to G5. Both occurrences are fixed.
- C6 parts that trace to G6:
  - the `PATTERN.md` `PATTERN-one-job-text` entry and the new `pattern/PATTERN-one-job-text.md`;
  - the "Shared job texts" section removed from `pattern/PATTERN-stencil-ownership.md`, with that entry's last clause dropped from `PATTERN.md`;
  - the fragment carrier added to `internal/heddleengine/placement-rules.md`.

  The report's "A PATTERN entry" section asks for each of these.
- C7 tighter overview lines for `PATTERN-stencil-ownership` and `PATTERN-heddle-instructions` in `PATTERN.md`. Forced by C6: the summary names the headroom line as the reason. The dropped heddle clause is still stated as the "Lym instructions in code" rule in `pattern/PATTERN-heddle-instructions.md`.
- C8 `contracts/stencils/jobtexts_test.go` and `jobtexts_list_test.go`. Traces to G7, G8 and OD5.
- C9 `TestStencils_NoEditRuleRestatement` and its synthetic rows removed from `parentdirective_test.go`. Forced by G8: the check moves to the phrase table's first row, and the same synthetic rows reappear as `JobPhraseSentences_*` subtests.
- C10 outcome updated in `docs/research/README.md` and in the study's preamble. Forced by `PATTERN-research-preamble`, since this change acts on the study.

Every change traces to a decision or is forced by one. Every Goal point is built.

**Findings**

1. LOW, class `scope`, location `PATTERN.md` (the `PATTERN-one-job-text` line).
   - Summary: the landed entry drops the clause "every other text includes or names it" from the entry the study proposes. The board entry asks for "the PATTERN entry", meaning the study's. The background file does not state the clause as a rule either.
   - Evidence:
     - the study's proposed entry, `docs/research/one-instruction-per-job.md:449`;
     - the landed entry, `PATTERN.md` diff line 12: "one shipped text per job's rules, a fragment or `specverb` spec, never a skill body";
     - the background's rule bullets, `pattern/PATTERN-one-job-text.md:8-15`.
   - Only `internal/heddleengine/placement-rules.md:20` carries the clause: "Every other text of a role that does the job includes or points at it".
   - Fix: add the clause to the background's first rule bullet. That keeps `PATTERN.md` within its headroom line.

Tool calls: none. Everything I needed was in my inherited context.
