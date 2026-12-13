---
round: 1
focus:
  - "internal/landingshed/finalize.go Call loop with autorun.go autorunStop: trace every path that can move the parent or open or merge a pull request (under-lock re-merge, merge-fixer commits, queue and batch gating, PR mode, resume into a later step) and settle whether each lands only a task head the autorun check has seen."
  - "internal/landingshed/autorun.go, the base-to-head range: with BranchPoint, parent merges into the task, a stacked or re-run landing, and the parentHoldsWork short-circuit, does the range hold exactly the autorun changes this landing adds to the parent, both for the halt and for the approval comparison from approval.TaskHead to head?"
  - "internal/autorunfiles Touched with the ChangedPaths reader and the os.Lstat presence test: check how renames, symlinked files or directories standing for a listed path, gitlinks, quoted or non-ASCII path names, case variants and non-regular entries come through, and whether any of them can place a file an editor or direnv would run without being named."
  - "internal/loomcli/autorunapprove.go: check who can record an approval (compare the admission rule of the sibling operator verbs such as pr-continue against the decision record's wording), whether a confined session can write the record's directory, and whether the approved head and listed files are what the operator actually reviewed in the worktree, including uncommitted or unmerged state."
  - "Nil-seam handling and wiring: autorunStop checks nothing when a seam is unwired, and Landing.AutorunApproval is listed in intentionallyNil. Does a test pin that the production landing deps fill every seam the check reads, and do the new tests in autorun_test.go and autorunapprove_test.go assert what their comments claim?"
  - "Comments, docs and commit messages: the diff shortens existing comments in finalize.go and landingdeps.go and lowers a file-length ratchet; check that no still-true information was lost, that the new claims (no tent writes the record, a later task in the same anchor gains nothing) hold against the code, and that the Loosened-Check trailers cover every widened check."
---

Seed for round 1. The change is one path list, a landing halt in Finalize and an operator approval verb.
The decision record defers the grants.yaml read_only entries and the check-start guard, so their absence is settled scope.
