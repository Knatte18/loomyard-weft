---
round: 1
focus:
  - "New exception lists (pattern/PATTERN-cwd-resolution.md, -fabric-boundary.md, -test-isolation.md, -config-layers.md, -single-repo-hub.md, -dobby-runs.md, -reed-panes.md): search production code for each rule's subject and settle whether every stated list and count (the only, three exceptions, these exceptions, one branch) matches what stands today, including the other engines importing lymcwd, other Geometry builders, other fabricengine file removals and other StackLayers callers."
  - "Same new wording, the other direction: does any exception permit more than the code uses (the 'A file may itself remove' categories in fabric-boundary, 'A caller may also read StackLayers' in config-layers, the stand-in clause in test-isolation, the tolerant-read and help-text clauses)? Read each named site to check the stated reason is true of it."
  - "Guard and rule text in step: compare destructiveGuardAllowlist in cmd/lym/destructiveguard_test.go, the sets and comments in cmd/lym/configstrictness_test.go, the language-table scan's exempt list and the kit enforcement test against the changed rule wording."
  - "Restatements of each changed rule: check PATTERN.md index lines, package doc comments, code comments and docs/ for text that still states the old rule, and settle whether docs/overview.md's Cwd Resolution Invariant section agrees with docs/shared-libs/lymcwd.md and the changed PATTERN-cwd-resolution."
  - "internal/actioncli/cli.go: with the deferred runproc.Remove gone, does the prune read actually clear an action runner's record, does any reader or test rely on it being removed at exit, and does a test cover the changed behavior?"
  - "internal/burlerengine verdict.go and roundcheck.go: does CheckReviewRound refuse and accept exactly what it did before the shared parseReviewHeader, with the same error text on each path?"
  - "cmd/lym/farmroute_enforcement_test.go and networkmodule_test.go: do the new //lym:only keys and //lym:watch globs cover every file whose change can turn each guard red, the test's own helpers and imported test support included?"
  - "Recipe and testdata comments on PR-Review: check 'follows beam.pull_request, GitHub's rules for the parent branch and the origin' against what the row's code reads."
---

Seed focus from the committed diff and the listed places in the decision record; no finding is presumed.
