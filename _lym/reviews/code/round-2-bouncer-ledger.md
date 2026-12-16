---
round: 2
ledger:
  - key: autonomy-triage-stencil-misses-waits-rules
    rounds: [1]
    status: resolved
  - key: readme-describes-old-triage-at-full
    rounds: [1]
    status: resolved
  - key: tenter-sections-dropped-from-package-doc
    rounds: [1]
    status: resolved
  - key: release-write-project-exception-keeps-drafts
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: hand-on-asks-release-of-released-tasks
    rounds: [1]
    status: resolved
  - key: settle-line-says-none-on-unread-board
    rounds: [1]
    status: resolved
  - key: retrocli-doc-names-two-writes
    rounds: [1]
    status: resolved
  - key: glossary-triage-agent-omits-release
    rounds: [1]
    status: resolved
  - key: release-write-depends-on-reach-wider-than-described
    rounds: [1]
    status: resolved
---

Round 1 raised nine findings. Round 2 shows eight resolved: the stencil, README, tenter doc sections, hand-on ask, settle line, retrocli doc, glossary and the depends_on guard.

One key stays open. The release write still tells the triage agent to keep a task in a live project a draft, though both rulings drop that exception. The fix is the deletion of one sentence in `triageAgentReleaseWrite` and the matching bullet in the change description.
