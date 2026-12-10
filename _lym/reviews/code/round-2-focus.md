---
round: 2
focus:
  - "In contracts/stencils/loom/loom-rubric-code-review-brief.md, settle whether the brief rubric gives the Code-Bouncer seed and judge the review range `git diff {{.review_base}}..HEAD` and the rule that a finding a `## Rulings` entry settles is not raised again, and whether contracts/stencils/rubric_test.go TestLoomRubrics checks the review_base marker in both code-review rubrics."
  - "In internal/shuttleengine/claudeengine/settings.go settingsDoc, its doc.go and testdata/settings-golden.json, settle whether `includeGitInstructions: false` ships without the one-launch check the amended entry requires before relying on an untested mechanism, and whether _lym/landing/summary.md and the outcome in docs/research/tokens/setup-context-2026-12-09/report.md and docs/research/README.md match how rank 9 and rank 3 are handled."
  - "In internal/loomcli/darnwiring.go wireDarn and preflightTableError, settle whether a failed board read for the entry's labels reaches Preflight with a way forward that fits a board read, and whether Preflight's stencils check reads the conditional darn fragments (sealed expectation, bug entry) so a missing or newer fragment halts at Preflight, with the fragment names taken from internal/darnengine rather than hard-coded."
---

The first entry covers the brief rubric's missing range and ruling rule.
The second covers the launch-check gap on ranks 9 and 3.
The third covers the darn Preflight error paths, which commits after the review range touched and no fresh reviewer has read.
