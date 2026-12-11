---
round: 1
ledger:
    - key: missing-config-worktree-refuses-launch
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: restart-stops-session-before-engine-path-probe
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: dangling-symlink-guarded-path-unreported
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: probe-trusts-changeable-file-modes
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: grants-beneath-guarded-directory-unseen
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: records-store-config-worktree-unprobed
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: check-timeout-comment-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: study-outcome-overstates-codex-probe
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised eight findings, all open.

The diff adds the write probe and routes every launch, resume and relaunch through it.
The two blocking defects are in which paths the probe is given and when it runs:
a missing `config.worktree` refuses launches in a linked worktree, and a restart probes the engine's paths only after the session is stopped.

Further gaps are in what the probe script can detect (dangling symlinks, modes the session can change, grants beneath a guarded directory) and in coverage of the records store's `config.worktree`.
The rest is a stale comment and an overstated outcome text.

The gap beneath a guarded directory waits on a choice by the parent.
