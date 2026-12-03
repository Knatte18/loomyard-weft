---
round: 1
ledger:
    - key: setup-script-sshd-socket-activation-port
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: start-program-test-bypasses-startfarm
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: pair-promises-later-start-for-any-error
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: ssh-exit-255-always-unreachable
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: setup-script-ready-despite-failures
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: integration-tests-read-operator-ssh-config
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: ssh-waits-log-no-teardown
      rounds:
        - 1
      status: open
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: pair-ssh-start-takes-no-start-lock
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: ssh-sent-pairing-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: empty-wslconfig-loses-networkingmode
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: port-change-leaves-old-proxy-and-firewall-rule
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: ipv6-nonroot-way-forward-invalid-uri
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: refused-pair-keeps-written-ssh-destination
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: no-ram-root-way-forward-starts-nothing
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: skipped-pairing-warning-names-pasted-command
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: start-script-stop-still-describes-window
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: setup-disables-password-auth-for-all-users
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: narrow-tier0-tests-duplicate-testfarmpair
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: redundant-sshpublickey-test-row
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
    - key: farm-start-log-unbounded
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
    - key: background-start-hand-rolled-reap
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, so every key is new and open.
The gating weight sits in the Windows/WSL setup script, the handling of SSH start failures,
and the integration tests' isolation from the machine running them.
`ssh-waits-log-no-teardown` carries BLOCKING here, raised from the review's MEDIUM because it cites a PATTERN entry.
The rest are leftovers of the removed pasted-command and console-window flow, smaller script and way-forward defects,
and test economy.
