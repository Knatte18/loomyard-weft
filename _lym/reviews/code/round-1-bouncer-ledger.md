---
round: 1
ledger:
  - key: project-skills-folder-declared-twice
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: board-policy-skill-listed-in-every-session
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: null-warp-exclude-rewritten-unloadable
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: motif-rule-not-landed
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: fabric-rewrite-test-one-key-rows
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: worktree-reed-yaml-keeps-retired-name
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: codex-project-skill-anchor-only
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: pattern-lym-files-stale-rendered-list
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: redundant-skillpath-row
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: rename-substring-overmatch
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised eleven findings, all open.
The BLOCKING one is the doubly declared `.claude/skills` folder.
The gating MEDIUM design findings are the session-wide skill listing, the null `warp_exclude` rewrite and the one-key fabric rewrite test.
The motif rule is a MEDIUM `decision` finding deferred to the parent.
The rest are LOW or NIT.
