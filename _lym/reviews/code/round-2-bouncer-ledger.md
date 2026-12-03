---
round: 2
ledger:
  - key: board-read-triggers-miss-orch
    rounds: [1]
    status: resolved
  - key: same-pass-tasks-not-chained
    rounds: [1]
    status: resolved
  - key: project-release-handled-two-ways
    rounds: [1]
    status: resolved
  - key: research-release-skips-run-cap
    rounds: [1]
    status: resolved
  - key: notes-filed-before-full-treated-two-ways
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: note-behind-waiting-note-released
    rounds: [1]
    status: resolved
  - key: orch-role-says-operator-releases-fix-notes
    rounds: [1]
    status: resolved
---
Round 1 raised seven findings on the full-autonomy release rules; round 2 resolved six of them.
The one still open is the bug note the dobby's triage holds, for example one filed before full autonomy was set.
Triage of bug notes acts only on notes a dobby line lists, and the dobby never lists a held note, so such a note is never released.
Round 2 files it as `design` where round 1 filed it as `decision`.
The proposed fix releases a bug note still a note past `beam.triage_wait_h` through the every-other-note section.
