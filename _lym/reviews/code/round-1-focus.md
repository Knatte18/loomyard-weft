---
round: 1
focus:
  - "Who carries `AllowPush`: enumerate every constructor of a launch spec in the tree, including resume, relaunch and recovery paths, and settle for each whether its session needs a push of its own. Check in particular that a resumed or restarted orch still carries the exemption."
  - "The `lym shuttle run` exemption (internal/shuttlecli/run.go): settle who can call the verb, including a run's own agent from its shell, and whether such a call hands that agent a session that may push raw, against the decision record's aim of taking the push from a run's agents."
  - "The decision record's 'To check' item: search the stencils, specs, plugin skills and Go-built prompts for any step a run role can only do with a push (remote branch delete, pull request fixer, rescue or cleanup steps), and settle whether each has a lym verb that runs the check."
  - "Driver guide (shed-template-driver-guide.md): verify against the code of `lym fabric cleanup` that the new stranded remote code branch recovery works as written, after the local branch delete, for the flags named and for what the report lists, and that the exception's proof and limits still hold for the remote deletion. Also settle whether the PATTERN-fabric-boundary wording agrees with it."
  - "`pushCommandPattern` and `gitSubcommandIn` (internal/shellguard): check which ordinary push spellings pass or are falsely refused in both engines, whether the refactor changes what the amend deny and the publish deny match, and whether the publish row's comment, steer and doc still say what each row does."
  - "Claims that lym pushes a run's commits by itself (both edit-directive.md files, the push steer): settle whether this holds for every worktree and branch a guarded session commits in, including runs outside a loom pipeline and throwaway repositories a review fork or a task's own work needs to push between."
  - "Tests: settle whether the changed and new tests in shellguard, claudeengine, codexengine and orchcli would fail if the push row were missing, installed for the orch, or unannounced, and whether any loosened assertion or edited expectation stopped checking what its name says."
---

Seeded from the decision record (written from the board entry, no interview) and the non-test part of the diff.
Test files were not read in this pass.
