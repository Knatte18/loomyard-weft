---
round: 1
focus:
  - "Revert completeness: compare HEAD with 77ef2fb2f's first parent across every file that commit touched; is each remaining difference one the decision record allows (a landed task's change or the ruled comment reflow), and did the revert keep or add anything else?"
  - "The reflow commit 0dcef2050 (internal/gitrepo/pull.go, internal/pairteardown/claim_test.go, internal/pairteardown/teardown.go): is it comment-only, is the doc-comment wording unchanged, does the shortened //gitexec:raw line stay on one line beside its call with its reason intact, and do the comments follow the repository's comment rules?"
  - "Commit messages of d9548d69e and 0dcef2050, the Loosened-Check trailer included: do the stated figures and descriptions match the diff, and does the trailer cover every test, fixture-builder cap and file length cap the revert removed or set back?"
  - "Leftover references: does anything outside the ruled line at docs/benchmarks/test-package-cost-ranking.md:37 still name internal/landingcore or another file, symbol, guard entry or test cost baseline that only 77ef2fb2f added?"
---

Seed for a revert task. A first look shows HEAD differing from the first parent of 77ef2fb2f in three files only, and 77ef2fb2f is a single-parent commit. The reviewer should confirm both against the range under review.
