---
round: 2
ledger:
  - key: project-skills-folder-declared-twice
    rounds: [1]
    status: resolved
  - key: board-policy-skill-listed-in-every-session
    rounds: [1]
    status: resolved
  - key: null-warp-exclude-rewritten-unloadable
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: motif-rule-not-landed
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: fabric-rewrite-test-one-key-rows
    rounds: [1]
    status: resolved
  - key: worktree-reed-yaml-keeps-retired-name
    rounds: [1]
    status: resolved
  - key: codex-project-skill-anchor-only
    rounds: [1]
    status: resolved
  - key: pattern-lym-files-stale-rendered-list
    rounds: [1]
    status: resolved
  - key: blast-radius-understated
    rounds: [1]
    status: resolved
  - key: redundant-skillpath-row
    rounds: [1]
    status: resolved
  - key: rename-substring-overmatch
    rounds: [1]
    status: resolved
---

Round 1 raised eleven findings; round 2 resolved nine of them.
Two stay open.
The `~` form of a null `warp_exclude` still keeps `~` as an exclude path, now at LOW since the file loads.
The motif rule is still not landed as the first repository entry, a `decision` finding held by the run's parent.
