---
round: 2
ledger:
    - key: gitrepo-push-destination-unpinned-git-spawn
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: readrepositoryconfig-refuses-valid-config
      rounds:
        - 1
      status: resolved
    - key: parse-cache-outlives-one-call
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: result-before-figures-are-baselines
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: legacy-remotes-file-refused
      rounds:
        - 1
      status: resolved
    - key: merge-danger-blast-radius-too-narrow
      rounds:
        - 1
      status: resolved
---
Round 1 raised six findings, one BLOCKING.
Round 2 reports three open, all carried from round 1, and three resolved (worktree listing on valid configs, legacy remotes files, blast radius wording).

- The push destination spawn stays BLOCKING: the split of `RemoteURL` was made, but the in-process half `ConfiguredRemoteURL` can still reach git through the config read's fallback and the first-read system config lookup.
- The parse cache is still process-wide. A later parent ruling (per-call cache) supersedes the arbiter's earlier one, and the review now classes it `design`.
- The Result section still lacks the two statements the rulings on it ask for.
