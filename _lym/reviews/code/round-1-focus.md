---
round: 1
focus:
  - "Rank 2 (Code-Bouncer brief rubric, `contracts/stencils`): does the brief form keep the finding classes and a one-line list of the rubric's dimensions, and drop no rule the full rubric needs to judge a finding?"
  - "Ranks 4 and 8 (judge and gate fixer pointed at `PATTERN.md`, `internal/pattern`, `internal/gatefixer`, `contracts/stencils/pattern`): do the reviewer and the fixer still carry the PATTERN constraints, and does each roles' prompt tell it where to read them?"
  - "Rank 3 and rank 9 (`permissions.deny` agent-type entry in `internal/shuttleengine/claudeengine/settings.go`, `includeGitInstructions: false`): does the diff or change description show the one-launch check of each mechanism, and does a cut whose mechanism failed get left out and named?"
  - "Ranks 6, 7 and 10 to 12 (shorter parent passage, seed/judge/verify passes preloading no skill, conditional writer bug and drift passages, `internal/parentdirective`, `internal/seatengine`, `internal/darnengine`, `internal/landingshed`): is each cut made as the study's section 6 describes, with no role losing a rule it needs, and does the one-tool-set rule still hold?"
  - "Scope: does the diff touch rank 1, 5 or 13, or anything outside ranks 2, 3, 4 and 6 to 12, and does the study's `status` and `outcome` in `docs/research/tokens/setup-context-2026-12-09/report.md` and `docs/research/README.md` match what landed?"
  - "Test economy and loosened checks in the changed tests (`parentdirective_test.go`, `pattern_test.go`, `seatengine/prompt_test.go`, `darnengine/spec_test.go`, `bouncer_judge_test.go`, settings golden): any assertion widened or removed, any new test on static prose, any tautological expectation?"
---

Focus covers the decision record's operator change: which cuts landed, which were left out, and whether each kept what its role needs.
