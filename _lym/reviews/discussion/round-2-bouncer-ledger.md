---
round: 2
ledger:
    - key: module-test-counterparts-vs-pattern-test-entries
      rounds:
        - 1
      status: resolved
    - key: discovered-offer-lacks-ssh-destination
      rounds:
        - 1
      status: resolved
    - key: authorized-keys-command-user-and-bound
      rounds:
        - 1
      status: resolved
    - key: revoke-frees-ports-on-older-root-step
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: policy-holds-no-key-and-setup-revision-still-rises
      rounds:
        - 1
      status: resolved
    - key: discovery-port-reaches-lan-and-other-users
      rounds:
        - 1
      status: resolved
    - key: pending-offer-collision-flood-and-pairing-code
      rounds:
        - 1
      status: resolved
    - key: offer-expiry-removes-live-peer-key
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: strand-bound-vs-first-peer-start
      rounds:
        - 1
      status: resolved
    - key: fresh-wsl-farm-records-own-user-mode
      rounds:
        - 1
      status: resolved
    - key: unit-restart-policy-vs-drain
      rounds:
        - 1
      status: resolved
    - key: tool-facts-unpinned
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: test-stand-ins-text-vs-job-stand-in
      rounds:
        - 1
      status: resolved
    - key: creel-machine-mail-on-peer-links
      rounds:
        - 1
      status: resolved
    - key: later-package-needs-second-root-step
      rounds:
        - 1
      status: resolved
    - key: root-owned-policy-directory-premise
      rounds:
        - 1
      status: resolved
    - key: module-versions-clause-contradiction
      rounds:
        - 1
      status: resolved
    - key: offer-without-release-key
      rounds:
        - 1
      status: resolved
    - key: hub-facts-stand-in-outside-declared-exception
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: revoked-peer-open-remote-forward-keeps-port
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: ssh-port-default-moves-sshd-off-22
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: test-support-package-vs-os-exec-ban
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised 18 findings. Round 2 closed 15 of them, carried 3 and raised 4 new BLOCKING ones.

- **Module boundary and tests:** round 1's counterpart, job stand-in and version points are settled. Open now: the hub facts reader's stand-in, and where the os/exec exemption sits in the module's test support.
- **Farm access and root steps:** open are a revoked peer's still-connected remote forward, how parked ports are freed once revokes stop raising the setup revision, and the 2222 port default on non-WSL machines.
- **Discovery and start:** open are expiry of a key the other machine may have approved, and tool facts still unsettled in the logon task, the restart settings and tagged machines.
- **Parent questions:** creel's machine mail and the later root step were answered by "Added after Discussion" entries.
