---
round: 2
ledger:
    - key: missing-config-worktree-refuses-launch
      rounds:
        - 1
      status: resolved
    - key: restart-stops-session-before-engine-path-probe
      rounds:
        - 1
      status: resolved
    - key: dangling-symlink-guarded-path-unreported
      rounds:
        - 1
      status: resolved
    - key: probe-trusts-changeable-file-modes
      rounds:
        - 1
      status: resolved
    - key: grants-beneath-guarded-directory-unseen
      rounds:
        - 1
        - 2
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: records-store-config-worktree-unprobed
      rounds:
        - 1
      status: resolved
    - key: check-timeout-comment-stale
      rounds:
        - 1
      status: resolved
    - key: study-outcome-overstates-codex-probe
      rounds:
        - 1
      status: resolved
    - key: guarded-symlink-replaceable-in-writable-directory
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised eight findings: two on which paths the probe is given and when it runs, several on what the probe script detects and covers, and two on text.
Round 2 reports seven of them resolved.

The one still open is the gap for write grants beneath a guarded directory.
An arbiter ruling (`arbiter-r1-5959d9`) keeps the probe at the directory's own path, on condition that the docs state the gap.
Round 2 finds that statement only in the landing summary, so what remains is wording in the named places.

Round 2 adds one defect in the probe itself:
a guarded path that is a symbolic link is judged by its target alone, though the session may be able to replace the link.
