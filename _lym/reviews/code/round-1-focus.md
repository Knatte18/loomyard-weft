---
round: 1
focus:
  - "internal/loomcli/pawlwiring.go writeNewBeamSettings: what does configengine.Set on the worktree layer write when the new beam has no beam.yaml, or one with only some keys? Settle whether any key besides pull_request gets pinned in the beam's file and so stops following the parent or prime, and whether the commit still succeeds in each starting state now that the AnchoredPathHasContent guard is gone."
  - "writeNewBeamSettings against 'written once, at creation' and 'an existing beam keeps its setting': trace every path that reaches Beam-Up's MarkBeam (first pass, resume after a halt at each step, a pair made on or taken over from another machine, lym adopt or root-drive) and settle whether any of them can overwrite a value on an existing beam or skip the write on a new one."
  - "Does the written value take effect everywhere beam.pull_request is read for a new beam? Settle it for tasks landing in the beam (project-chain lookup, including a nested beam and a worktree-local or run_settings value) and for a lym beam create run where a higher-precedence layer would beat the beam's own file."
  - "With the value in the beam's own file, the beam's own landing, lym beam ready, lym beam pr open and lym beam merge-parent also meet it. Settle whether each still behaves as the decision record's 'What stays the same' says, including whether a merge from the parent can conflict with or replace the beam's beam.yaml value, and whether any help, doc or role text still describes a new beam as waiting for a pull request review."
  - "internal/landingshed/finalize.go configChangeNotice: beam.pull_request is now unnamed on every beam landing. Settle whether this also hides a change the answer key would not count as the start value, such as one the operator made later, and whether the changed comment and the finalize_test cases still check what they say."
  - "New-beam descriptions (lym beam create help, README, docs/overview.md, contracts/orchrole/role-beams.md, beamcli and pawlengine docs): check each claim against the code, including the role's 'a value set before that is overwritten' and the lym config beam command it gives, and whether the trimming of createCmd's Long text dropped any information a reader needs."
---

Seeded from the decision record and the single commit 6f436017d. Nothing has been reviewed yet; each entry is an open question.
