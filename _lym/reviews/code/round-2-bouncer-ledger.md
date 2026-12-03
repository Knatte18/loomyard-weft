---
round: 2
ledger:
  - key: setup-script-sshd-socket-activation-port
    rounds: [1]
    status: resolved
  - key: start-program-test-bypasses-startfarm
    rounds: [1]
    status: resolved
  - key: pair-promises-later-start-for-any-error
    rounds: [1]
    status: resolved
  - key: ssh-exit-255-always-unreachable
    rounds: [1]
    status: resolved
  - key: setup-script-ready-despite-failures
    rounds: [1]
    status: resolved
  - key: integration-tests-read-operator-ssh-config
    rounds: [1]
    status: resolved
  - key: ssh-waits-log-no-teardown
    rounds: [1]
    status: resolved
  - key: pair-ssh-start-takes-no-start-lock
    rounds: [1]
    status: resolved
  - key: ssh-sent-pairing-untested
    rounds: [1]
    status: resolved
  - key: empty-wslconfig-loses-networkingmode
    rounds: [1]
    status: resolved
  - key: port-change-leaves-old-proxy-and-firewall-rule
    rounds: [1]
    status: resolved
  - key: ipv6-nonroot-way-forward-invalid-uri
    rounds: [1]
    status: resolved
  - key: refused-pair-keeps-written-ssh-destination
    rounds: [1]
    status: resolved
  - key: no-ram-root-way-forward-starts-nothing
    rounds: [1]
    status: resolved
  - key: skipped-pairing-warning-names-pasted-command
    rounds: [1]
    status: resolved
  - key: start-script-stop-still-describes-window
    rounds: [1]
    status: resolved
  - key: setup-disables-password-auth-for-all-users
    rounds: [1]
    status: resolved
  - key: narrow-tier0-tests-duplicate-testfarmpair
    rounds: [1]
    status: resolved
  - key: redundant-sshpublickey-test-row
    rounds: [1]
    status: resolved
  - key: farm-start-log-unbounded
    rounds: [1]
    status: resolved
  - key: background-start-hand-rolled-reap
    rounds: [1]
    status: resolved
---
Round 1 raised every key, mostly on the Windows/WSL setup script, SSH start failure handling, test isolation,
leftovers of the removed pasted-command and console-window flow, and test economy.
Round 2's review marks each prior finding resolved and raises none, so no key is open and the loop converged.
Its unraised observations are listed in the round 2 verdict file and carry no ledger key.
