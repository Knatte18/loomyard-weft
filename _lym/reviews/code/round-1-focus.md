---
round: 1
focus:
  - "batch_gate across every digest path (record-batch, recover-batch, classify, reset, the failed, dead and waiting digests, a re-recorded or recovered batch): does a red gate judged unrelated ever drop out of the recorded state, or does an earlier attempt's result get lost or misattributed?"
  - "The summary.md section and appendRecordedSections in internal/websterengine: on which run exits and resumes is the section written, can it be duplicated or skipped, is AppendAuditWarnings safe with an empty list now that the length guard is gone, and does the appended summary still pass whatever reads it?"
  - "batch_gate validation in internal/runplan/report.go against the implementer, recovery and master stencils: do all prompts that lead to a report state rules the parser accepts, including for FAILED and NEEDS_PARENT reports, and can an OK report over a red gate still be recorded with no trace?"
  - "The refitted dag coefficients in internal/batcher/template.yaml: do the calibration doc's and change description's figures follow from the recorded components and docs/research/weaver-tuning-bench.md, and does any doc, comment or test still describe or depend on the old coefficients or an unmeasured dag profile?"
  - "Part 1 asks for estimates calibrated to measured peaks: with zeroed test-file and Uses weights and after-estimates that miss in both directions, check what the refit does to batching (single cards over budget, how batches split) and whether docs and the description state this accurately."
  - "Merge danger: check the two-way door and the blast radius 'webster' against which implementers batch with the dag profile and which binaries read the report and state formats that gain batch_gate."
  - "Test coverage of the new behaviour: each parser refusal, digest carry-through, the previous-batch line, the progress trail and the summary section; and whether any existing assertion was loosened."
  - "Commit messages of the range: is a Root-Cause trailer owed given the amended board entry's two parts, and do the claims of improvement carry before and after figures?"
---

Seed pass; no findings are judged here.
The answer key is the decision record's `## Goal` board entry alone, with no plan.
