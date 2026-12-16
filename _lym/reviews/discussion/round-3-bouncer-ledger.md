---
round: 3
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
      status: resolved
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
      status: resolved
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
      status: resolved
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
    - key: revoked-peer-open-remote-forward-keeps-port
      rounds:
        - 2
      status: resolved
    - key: ssh-port-default-moves-sshd-off-22
      rounds:
        - 2
      status: resolved
    - key: test-support-package-vs-os-exec-ban
      rounds:
        - 2
      status: resolved
    - key: module-tests-need-lym-language-facts-and-release-probe
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: replaced-key-keeps-listener-on-reused-ports
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised 18 findings, round 2 raised 7, round 3 raised 2.

- **Closed:** all round 1 and round 2 keys, including the three that recurred (ports freed after a revoke, expiry of a live peer's key, unpinned tool facts). The round 3 review finds no defect in them.
- **Open, both BLOCKING design:** the module's tests need lym's language-table facts and a release-probe answer that the two declared stand-ins do not cover (F26), and a re-approval with a replaced key keeps the ports an old connection may still hold (F27).
- **Noted, not findings:** the review lists points outside the round's scope, among them no stated root step for approved packages, and the sshd port move in D11.
