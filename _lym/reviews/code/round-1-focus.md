---
round: 1
focus:
  - "internal/quarrycli/move.go, openDestinationDir: which destinations now escape the worktree root? Check the choice between the two roots for spellings with '..', absolute paths, the bare link path, a non-link or missing .scratch, and links inside the worktree or inside the scratch target, and whether anything outside those two directories can be written."
  - "internal/quarrycli/move.go, moveLines: does every step that touches the destination use the chosen directory and name? Check destination parsing and validation before the root is opened, the same-file and hard-link paths across two roots, the path:line form on a scratch file, and what the answer reports."
  - "internal/quarrycli/cli.go: is the scratch link anchored correctly in hub mode with a non-root anchor, where destinations are repository-relative, and in standalone mode from a subdirectory? Does the help text's '.scratch' wording match what is accepted in each?"
  - "ScratchLinkPath signature change (internal/fabricengine/scratchlink.go): are all callers updated, and does importing fabricengine from quarrycli respect the repository's import and layering rules?"
  - "internal/quarrycli/verbs_test.go: does the new case fail without the fix, and are the new behaviour's edges (existing scratch destination, refusal of other outside links, anchored worktree) covered in proportion to the test-economy dimension?"
---

The decision record holds only the goal, imported from issue #559; its other sections are empty, so scope is judged against that goal.
It asks for either a destination under `.scratch` or a way to delete a span, and the diff takes the first.
