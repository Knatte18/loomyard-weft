---
round: 2
focus:
  - "Anchor resume, `UnaccountedMoveChanges` in internal/fabriccore/anchor.go and `refuseUnaccountedMoveChanges` in internal/fabricengine/anchortarget.go: for each state a move from the old anchor to the new one can be left in (a kill inside `git mv` before or after the index write, a half-failed undo in `restoreMovePathsToHead`), does the re-run finish the move, and for each change someone else made after the kill (unstaged, staged, or an edit to a moved copy), does it refuse and keep the file?"
  - "Anchor resume tests: do the tests in internal/fabriccli/anchor_integration_test.go, internal/fabricengine and the `TestAnchorRules/UnaccountedMoveChanges` rows drive a killed move through its resume, and would they fail if the restore ran before the refusal or the status read got the wrong pathspecs or anchors?"
  - "`DropLocal` in internal/fabricengine/destroy.go: where does the tip re-check sit relative to the removal of untracked files and to `ResetKeep`, and what is lost or left untagged when a commit lands at each point between them?"
  - "The `ReplayStopsWhileOriginsBoardTipIsUnreadable` row in internal/fabricengine/broadsync_test.go: does the push path reach `weftEndedCandidates` in this row (past `fetchBoltBranch` in pushclassified.go), and would the row fail with the fix removed?"
  - "docs/research/bug-hunt-fabric.md preamble and its entry in docs/research/README.md: do they state what the diff `git diff 2a554112b1cffcf9c388079e41b2337cd160759b..HEAD` does to the study's filed faults, as PATTERN-research-preamble asks, and agree with each other?"
  - "internal/fabriccli/removeorigin_test.go: do the name and doc comment of each test describe the case its body builds, and does it match the doc on the remote read in remove.go?"
---
