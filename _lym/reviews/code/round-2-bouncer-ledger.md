---
round: 2
ledger:
    - key: attach-host-form-names-declared-twice
      rounds:
        - 1
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: deploy-env-path-list-judged-as-one-path
      rounds:
        - 1
      status: resolved
    - key: overview-area-entry-stale
      rounds:
        - 1
      status: resolved
    - key: window-verb-host-side-untested
      rounds:
        - 1
      status: resolved
    - key: ide-hibernate-criteria-not-exercised
      rounds:
        - 1
      status: resolved
    - key: pending-commit-mid-deploy-untested
      rounds:
        - 1
      status: resolved
    - key: holdscommit-misreports-broken-clone
      rounds:
        - 1
      status: resolved
    - key: window-verb-reports-open-window-failed
      rounds:
        - 1
      status: resolved
    - key: unreachable-direct-child-check
      rounds:
        - 1
      status: resolved
    - key: test-message-misplaced-space
      rounds:
        - 1
      status: resolved
---
Round 2 left one key open: `attach-host-form-names-declared-twice`, now narrowed to the reed command word.
`areacli.HostAttachCommand` builds the window's argv, while `reedcli` keeps the literal `Use: "reed"` and a `cmd.Name() == "reed"` skip check.
The fix is local: reference the constant at both sites, so it is mechanical.
The other nine round 1 keys are resolved.
