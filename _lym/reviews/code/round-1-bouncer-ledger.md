---
round: 1
ledger:
    - key: red-first-overlay-routed-to-farm
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: runner-mode-word-declared-twice
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: bare-config-key-names-in-gatecli-doc
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: refused-farm-redial-warns-every-time
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: test-stand-ins-for-repo-modules
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: oversized-run-request-no-fallback
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: status-up-for-other-protocol-farm
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: raw-git-pin-widened-without-trailer
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: untested-exclude-patterns-end-to-end
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: untested-runner-guard-settings
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: untested-server-cleanup-on-lost-connection
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: untested-listener-replacement-drain
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: untested-farm-attempt-outcomes
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: untested-lease-request-carry-and-hooks
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: farm-lost-during-upload-recorded-no-verdict
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: empty-run-end-drops-buffered-output
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: farm-wait-reported-as-local-slot-wait
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: started-hook-fires-twice-on-fallback
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: modified-stamp-ignores-global-excludes
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: exclude-precedence-inverted-on-farm
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: symlinked-tracked-directory-breaks-unpack
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: rerun-slot-wait-unrecorded
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: stale-farm-listen-help
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: gate-slot-background-omits-farm-lease
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: crash-signal-exit-code-rule-duplicated
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: untested-failing-tree-send
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: untested-symlink-and-mode-unpack
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: untested-smaller-behaviours
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: non-discriminating-status-and-rerun-assertions
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
## Round 1

Every finding is new and open.
The blocking ones are the farm routing of red-first runs, three repository-rule breaches
(a twice-declared constant, bare config key names, a repeating Warn) and the hand-written test stand-ins.
The stand-in finding is class `decision`: the review says the plan cards ask for the fakes while the repository rule forbids them,
and offers either replacing them or a ruling by the run's parent.
The remaining findings are behaviour defects on the farm path, test coverage gaps and stale text.
Several coverage rows depend on the fakes the stand-in finding questions, so settling it can move where those rows land.
