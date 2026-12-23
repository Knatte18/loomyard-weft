---
round: 1
ledger:
  - key: missing-go-bin-dir-fails-after-gate
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: red-gate-message-says-remove-installed-lym
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: listener-started-from-temp-build-dir
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: adopt-takes-moved-head-deploy-as-done
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unstamped-build-refused-after-install
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: install-errors-omit-what-changed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stale-gate-before-signing-texts
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: deploy-lock-free-during-gate-texts
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farm-texts-signed-release-not-installed-lym
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: the reviewer found that the new order (build, gate and moved-`HEAD` check before any change to the machine, lock taken just before the install) does what the board entry asks.
The open items are two MEDIUM failure-path defects in `tools/deploy/signeddeploy.go`, three LOW design edge cases, and four LOW text and coverage items.

The reviewer rejected, with reasons: exit code 0 on a moved `HEAD` as a defect of the deploy itself, the removed moved-`HEAD` rows and `releasesource_test.go` as a loosened check, the missing lock-held and listener-start tests, the stale comments in `lymnet/farmcore/route.go`, and the dirty-tree check in `checkUnmoved` as unrequested scope.
