---
round: 1
focus:
  - "docs/research/git-call-census.md, ranked proposals and their 'production behaviour' column: for each, read the call sites and settle whether 'same refs / commits / answers / config' holds in every case the code handles, notably the single fetch (tags, prune scope, non-default refspecs), commit-first (hooks, empty commits, pathspecs, merge in progress), MERGE_HEAD from file, refs and config read in process, and the kept HasUnpushed, ls-remote and headIdentity answers, where a write by another process could make a kept answer stale."
  - "docs/research/git-call-census.md, savings arithmetic: settle whether the per-row savings, the ranking and the 'about 6,600, a sixth' total follow from the report's own counts, and whether rows that remove the same calls (for example the CommitsNotIn, rev-list --left-right and HasUnpushed rows) are counted twice."
  - "docs/research/git-call-census.md, tables and per-package text: check that totals, fixture/code/children splits, argv-shape counts and caller attributions agree with each other and with the source, including functions named as callers that may not exist or may not run that argv."
  - "The report against the decision record's Question, Method and Output: settle whether each departure is stated and justified (trace2 census flags instead of GIT_TRACE, fixture/code split, the 2,300 versus 5000 range, the three failing loomcli subtests whose git is missing, a named cheaper form for each top call including those left without a proposal, and the cat-file --batch conclusion)."
  - "internal/clihelp/exec.go: settle whether the nil-args fix covers every in-process path that hands cobra an argument list (the report says three subtests still fail by another path), and whether a test pins the new behaviour of Execute and ExecuteIn."
---

Seed for round 1: the diff is one research report, its index entry and a small fix in `clihelp`.
