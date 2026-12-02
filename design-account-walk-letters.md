# hubreconcile's walk renames default and account numbers to letters in beam.yaml and board entries

`account-walk-letters` · Task · enhancement, reconcile, dobby, board · draft

Decision record: [Sketch](decision-account-walk-letters.md)

Depends on: [`account-orch`](design-account-orch.md), [`config-version-skew`](design-config-version-skew.md)

Filed from the Sketch `claude-accounts-design`.

Takes: account-letters' legacy reading and letter list
Delivers: D1's walk steps: the value-rename step renames default and a number 1 to 26 in each walked worktree's beam.yaml and in every board entry holding an account value, run_settings or not, committed with the step's run_settings rename; a number above 26 is left as it is; on a hub that sets claude.account_letters, the hub-wide step first adds every letter the renames will write and the list lacks, and a rename whose letter the committed list lacks waits for a later walk; no machine file is touched
Exports: nothing new

The part changes these packages:

- internal/hubreconcile (about 350 changed lines)
- internal/dobbyengine (about 150 changed lines)
- internal/boardengine (about 120 changed lines)
