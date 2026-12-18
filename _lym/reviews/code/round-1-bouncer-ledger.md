---
round: 1
ledger:
    - key: gitrepo-push-destination-unpinned-git-spawn
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: readrepositoryconfig-refuses-valid-config
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: parse-cache-outlives-one-call
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: result-before-figures-are-baselines
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: legacy-remotes-file-refused
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: merge-danger-blast-radius-too-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised six findings: F1 (BLOCKING, gitrepo's push destination spawns git outside its pinned runners), F2 (MEDIUM, worktree listing now fails on configs git accepts), F3 (MEDIUM decision, parse cache lifetime), F4 (MEDIUM decision, before figures are baselines), F5 (LOW, legacy remotes files) and F6 (LOW, blast radius wording).
All are open; none recurs from an earlier round.
