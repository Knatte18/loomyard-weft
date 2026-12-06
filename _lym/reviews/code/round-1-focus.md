---
round: 1
focus:
  - "internal/configreg/runsettings.go: does SettingsMover.Move give the same result as the old per-block MoveSettings for every input? Check the skip rule (a module's moves run only when the object holds an old key), the whole-key prefix walk for a profile name holding a dot, and cross-module expansion run only for areas the object holds."
  - "internal/configsync/hubbase.go against the old ReconcileHubWideAt in configsync.go: does decideHubBaseFile keep every seed, follow, move and prune rule, and the dry-run and apply split? Check that the shell writes exactly the bytes returned, and writes nothing when nothing changed."
  - "The shell's new reads: the summary says an unreadable template base beside an absent models.yaml without SeedDefaults now fails the run. Is that failure intended by the board entry, and does the Merge danger call ('two-way', blast radius 'config') fit a change to when a hub reconcile fails?"
  - "internal/configsync/configsync_test.go: is every behaviour the old tests pinned still covered at the cheapest tier? Compare the removed assertions with the rows and with TestReconcileHubWideAt_WritesOnlyOnApply, and check for any assertion the diff widens or drops without a Loosened-Check trailer."
  - "Test economy in configsync_test.go: do the new rows compute their expected value by calling decideHubBaseFile or the same formula, and does any new test duplicate another's coverage?"
  - "Does the 'second decision over the first one's output' stand in for the second apply faithfully, so that idempotence is still checked on the same bytes the old test wrote?"
  - "Change description measurements: do the before and after figures come from the command the board entry names, and do they bear out the claim? Check the CPU-profile claim, which carries figures but no command, and the board entry's request for two runs per tier the package has."
  - "internal/configreg/doc.go and docs/research edits: do they state what the diff does, and do they name the tooling that wrote the change?"
---

Seed focus derived from the board entry under `## Goal` (the record has no other filled section), the change description and the commit list.
