---
round: 1
focus:
  - "internal/dobbyengine/triage.go orchReleases against internal/autonomyengine/release.go offerDrafts and planOffers: the line reads the release-draft row from each note's level and cells, the offer from the made task's. Do the two give the same answer for every task made from a line (bundles, bundled-fixes or other project, `feature` label, per-entry overrides, unread chain)?"
  - "Release of a task that sits in a project: the offer releases such a task only through its project once every draft member qualifies. Does the new same-step instruction (role-triage.md, autonomy-kind-triage.md) keep or bypass that rule and the other conditions the offer checks, such as parks and raddle-filed tasks?"
  - "Waits named on the line (releaseWaits, triageNotes ModuleWaits) against planOffers' waits and the record's Goal: compare which tasks and drafts are named, cycle filtering, and notes of other lines, of earlier ticks or made into tasks by the triage agent."
  - "`the task made from <older note>`: trace what the orch does when that older note yields no task, is left out, is handed on, is held draft, or is bundled with others; does the instruction text settle each case?"
  - "Every path that builds a triage or sweep line, including the one for a line the triage agent hands on or fails to take: does each ask what doc.go and the change description say it asks?"
  - "Other texts that state who releases a draft or how (internal/heddleengine/board-policy.md, which enforces the release-draft row, orch-role.md, other stencils and stopclass rows, package docs): do any still disagree with the same-step release?"
  - "internal/beamcli/dobbytriage.go: the board config now loads at each notes read from the dobby's worktree layers. Check that its vocabulary and module-label notion agree with the one the offer uses (SharedModuleLabels), and what a load failure does to the tick."
  - "Tests: which of the new behaviours would still pass if broken, such as the sweep-line release, a line with mixed release readings, and the ModuleWaits status filter (draft, done, running, released)?"
---
