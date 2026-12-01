---
round: 2
ledger:
    - key: duplicated-proc-scan-farmkit-farmserve
      rounds:
        - 1
      status: resolved
    - key: init-wait4-reap-no-pattern-departure
      rounds:
        - 1
      status: resolved
    - key: process-end-checks-match-only-wrapping-shell
      rounds:
        - 1
      status: resolved
    - key: test-shared-userns-flag-forces-fallback
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: server-binary-execute-bit-for-run-user
      rounds:
        - 1
      status: resolved
    - key: shared-cache-contents-stay-root-owned
      rounds:
        - 1
      status: resolved
    - key: mount-walk-skip-rules-untested
      rounds:
        - 1
      status: resolved
    - key: fallback-retries-on-any-start-error
      rounds:
        - 1
      status: resolved
    - key: refuse-then-retry-branch-untested
      rounds:
        - 1
      status: resolved
    - key: run-user-failure-misnames-way-forward
      rounds:
        - 1
      status: resolved
    - key: bind-remount-clears-nosymfollow
      rounds:
        - 1
      status: resolved
    - key: orphan-reaping-untested
      rounds:
        - 1
      status: resolved
    - key: read-only-root-pinned-only-indirectly
      rounds:
        - 1
      status: resolved
    - key: root-mode-preparation-untested
      rounds:
        - 1
      status: resolved
    - key: two-lymdirs-constants-claim-farm-go-dir
      rounds:
        - 1
      status: resolved
    - key: second-exported-farm-server-start
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 2 resolved every round-1 key but one.
`test-shared-userns-flag-forces-fallback` stays open: the parent ruled it in scope, and the gatecli farm rig still passes `-test-shared-userns` (F17, design MEDIUM).
Its fix removes the flag and moves the low-free-space row's RAM root resize into the test, so it is `design-wrong` and needs a fresh review.
The F9 fix raised one new key, `second-exported-farm-server-start` (F16, BLOCKING): `lymbin.StartFarmAsNamespaceRoot` is a second farm-server start against PATTERN-test-isolation.
Its fix is local and fully specified: grant `CAP_SYS_RESOURCE` in `StartFarm` and delete the second start, so it is `mechanical`.
