---
round: 2
focus:
  - "In internal/autorunfiles/autorunfiles.go (isAutorun and AutorunFilesChanged): for every listed file and directory pattern, can a committed change make an editor or shell run a listed file while no changed path matches? Consider symlinks and gitlinks at each leading directory and at the file itself, letter case, and nesting depth, and whether harmless neighbouring paths stay unmatched."
  - "In internal/landingshed/finalize.go (Call and landUnderLock) and internal/landingshed/autorun.go (autorunStop): does every path that lands a task head, by parent-side merge, merge on GitHub or batch landing, run the autorun check on that exact head? Include the merge of the parent under the lock with its conflict session, the merge-in-required retry, the runs with the queue off, and the release of the lock when the check stops the run."
  - "In internal/loomcli/autorunapprove.go (autorunApproveVerb and autorunApproveCmd): is the content the operator is told to review the same content the recorded head holds, including uncommitted, deleted and untracked paths in the task worktree?"
  - "In internal/loomcli/autorunapprove.go: which callers can record an approval? Compare its admission checks with those of pr-continue in internal/loomcli/prcontinue.go, against the requirement that the operator approves from a host shell and that agent sessions are not trusted."
  - "In internal/landingshed/autorun.go (autorunStop): when does a stored approval record hold? Check which of the record's fields are read, whether a record left by an earlier task in the same anchor can approve a later change, what the halt reason says when the comparison with the approved head fails, and whether the PATTERN-lym-files text about the record matches the code."
  - "In the committed diff from 991d27bdb1477b36589a13713a21bb73fa79351d to HEAD: do the tests for the autorun list, the landing halt and the approval verb fail if the behaviour they name is removed, and do the package docs (including internal/lymdirs/doc.go) and the change description agree with the code?"
---

The entries cover the list's matching, the heads the halt sees, and what an approval binds and who may give it.
