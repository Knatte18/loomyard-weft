---
round: 1
focus:
  - "internal/orchcli/rules.go and rules_test.go: does `lym orch rules --from` write `repo-orch-rules`, and does a hub that still holds an `orch-rules` entry keep rendering and migrate cleanly on the next write, with no duplicate or lost entry?"
  - "contracts/orchrole/*: does the role text carry every hub-wide orch rule the Goal lists (hard-cap settle under full autonomy, fast lane, orch note, `lym loom decision add`, background `circling` and `resume`, `lym board get` membership, `land_notice`, paused adopted runs, `lym fabric add` bench worktrees, no hand edits of lym-managed files, creel hub-to-hub mail), each once, with no repository-only rule leaking in?"
  - "internal/heddleengine/board-policy.md: is each rule stated once, are the autonomy exceptions and `ly:board` skill content gone, does the file name the stencils under `contracts/stencils/autonomy/` instead of 'its autonomy file', does the motif threshold (three or more tasks, or a Discussion-worthy design) replace 'tapestry-sized work', and does it state every profile `lym board profiles` lists, `lean` and `driver` included, naming no model or bound?"
  - "Rules the Goal says to drop (release only on go-ahead, intake only when asked, `motif-threshold` and its copies) and entries it says to remove (`orch-operator-rules`, `operator-profile`) or add (`operator-rules`): which of these does the diff land, and is any rule weakened or lost rather than moved? Check the tracked shipped.json change against the rest of the diff."
  - "darn-fragment-make-change.md and darn-fragment-make-change-gated.md, and the `lym-plan-edits-before-gate` text: only the after-measurement note and the `lym-batching` repeat are removed, with no other stencil rule dropped or weakened."
  - "The change description and commit messages: do their claims match the diff, and do the Merge danger door and blast radius cover the `rules.go` behaviour change?"
  - "internal/orchcli/rules_test.go: does the changed test still check what it names, and is any assertion loosened or any test added that duplicates existing coverage?"
---

The board entry is the only answer key; its record sections other than `## Goal` are empty.
