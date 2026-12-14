---
round: 1
ledger:
    - key: verb-refusal-read-before-wait
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: unbounded-waits-outside-wakeup-guard
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: circling-action-names-repeated-literals
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: dev-dir-symlink-escape
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: dobby-pass-cut-during-view-action-wait
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: cli-cobra-viewcli-line-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: tierpurity-allowlist-without-loosened-check
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: windows-cancel-refuses-own-record
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: stale-refusal-under-later-halt
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: farm-panel-hides-bind-cause
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: end-reports-done-before-record-registered
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: bad-gate-host-fails-whole-farm-read
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: autonomy-child-not-detached
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: header-slots-and-account-bar-states-missing
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: design-wrong
    - key: cap-refusal-names-no-action
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
    - key: refusal-page-lacks-dev-mark-and-reload
      rounds:
        - 1
      status: open
      class: scope
      severity: NIT
      fix: mechanical
---
Round 1 raised 16 findings, all open: 3 BLOCKING, 5 MEDIUM, 6 LOW, 2 NIT.

- **Action plumbing:** a verb's refusal is lost because stdout is read before the child is waited for, and the tests accept the generic text in its place.
  An end can also report done before the child's record exists.
- **Waits and shutdown:** two new unbounded waits are outside the wakeup guard, and the anchor move does not read the dobby passes again after waiting for view actions.
- **Dev mode:** links can leave the dev directory, and refusal pages lack the dev mark and reload.
- **Conventions and records:** duplicated action names, a stale viewcli package list, and a widened test allowlist without a trailer.
- **Header:** the slot squares and account bar states of the spec are missing.
  Its fix adds a field to an interface and leaves the source of the slot total unverified, so it is marked `design-wrong`.
