---
round: 2
focus:
  - "internal/hubreconcile/walk.go (reconcileWorktree, walkHub, reconcilePair) and internal/dobbyengine/accountrename.go (RenameWorktreeValues, AccountLetterList): on every path that renames a legacy account number in a worktree's beam.yaml, including a walk whose hub-wide step is skipped on a dirty board and a pair call, is the letter written only when the board's committed claude.yaml lists it?"
  - "The same files: does a rename that is held get applied by a later walk once the list is committed, with no path that holds it for good, and does the default-to-auto rename behave as the answer key asks while numbers are held?"
  - "internal/hubreconcile/doc.go, the reconcileWorktree doc comment and pattern/PATTERN-config-layers.md: does each statement about when an account rename waits match what the code does?"
  - "internal/hubreconcile/accountletters_integration_test.go: would the tests fail if a board entry's run_settings were dropped or altered while its account field is renamed, and if a worktree rename used a letter that only an uncommitted claude.yaml lists?"
---
