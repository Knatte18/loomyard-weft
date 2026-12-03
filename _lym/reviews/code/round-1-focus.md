---
round: 1
focus:
  - "internal/hubreconcile/walk.go and accountletters.go: a rename must wait while the committed list lacks its letter. Does hubAccountLetters, read from the board's default layer in both carryMovedRunSettings and reconcileWorktree, ever see a list that is uncommitted or unpushed (hub-wide commit or push failed, restore incomplete, hub-wide step skipped, uncommitted hand edit)?"
  - "Walk ordering and failure paths: does every path that renames an entry's account field or a worktree's beam.yaml run only after the commit that widens the list, and is the entry rename committed with the run_settings rename? Trace a failure between the list write, the hub-wide commit, the entry carry and each worktree commit."
  - "RenamedAccountLetters against what the walk later renames: compare the set of entries and worktrees read for letters with the set renamed. Check unreadable or mid-merge worktrees, a letter first seen after the hub-wide step, and whether the skipped result and stale stamp make a later walk converge without failing every verb or repeating mail."
  - "addRenamedAccountLetters writing claude.account_letters: check that the written value keeps the file's other content, that the widened list passes the claude module's validation (order, duplicates, letter forms), that a list set in a form or layer hubAccountLetters does not read is handled, and that the changed file is restored and reported like the other hub-wide writes."
  - "internal/dobbyengine/accountrename.go and reinterpret.go: check legacyAccountRename against how beamsetting reads legacy values (YAML integer, text, zero, leading zeros, above 26, null) for both beam.account and beam.task_account, and that configengine.Set accepts every file it is asked to rewrite."
  - "internal/boardengine.RewriteEntrySettings: does saving entries that hold only an account field behave for every entry kind and status, including run-held ones, and does every caller and doc reference follow the rename?"
  - "PATTERN-config-layers edit, doc comments, log and mail wording, and the change description: do they match the code, including the claim that no machine file is read or written, and the Merge danger door and blast radius given that board entries, tracked beam.yaml and the hub letter list are rewritten?"
  - "Tests: does the integration test show that the list commit lands before the worktree rename and that a skipped hub-wide step holds it, and were any existing assertions in reinterpret_test.go or the seam enforcement allowlist widened or removed?"
---

Seeded from the decision record and a read of the non-test diff in the review range.
No finding is judged here.
