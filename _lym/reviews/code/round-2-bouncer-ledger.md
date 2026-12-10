---
round: 2
ledger:
  - key: tenting-restart-stops-before-tenter-check
    rounds: [1]
    status: resolved
  - key: tenting-restart-no-resume-capability-guard
    rounds: [1]
    status: resolved
  - key: bolt-git-common-dir-no-placeholder
    rounds: [1]
    status: resolved
  - key: relaunch-does-not-update-strand-warning
    rounds: [1]
    status: resolved
  - key: missing-layer-notice-only-four-runners
    rounds: [1]
    status: resolved
  - key: operator-launch-unconfined-on-policy-error
    rounds: [1]
    status: resolved
  - key: bolt-pull-tenter-change-not-detected
    rounds: [1, 2]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: hub-wide-grants-move-to-tenter-unaddressed
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: tenter-check-runs-in-runner-environment
    rounds: [1]
    status: resolved
  - key: relaunch-doc-and-logs-speak-of-account-only
    rounds: [1]
    status: resolved
  - key: relaunch-error-double-prefix
    rounds: [1]
    status: resolved
---
Round 1 opened eleven keys around the tenting restart, the Bolt git common dir, strand warnings, the missing-layer notice, the operator launch, and wording.
Round 2 resolves nine of them with code evidence: the tenter check runs before any stop, unresumable runs short-circuit, `bolt_git_common_dir` is a placeholder, `RelaunchSpec` carries `Warning`, notices go through the launcher's notifier, the operator launch refuses on a policy error, the check drops inherited `TENTER_CONFIG_DIR`, and the relaunch wording and error prefix are fixed.

Two keys remain open as parent decisions, both MEDIUM and non-gating:
`bolt-pull-tenter-change-not-detected` (scope, round-2 F1) — a pulled `_tenter/` change surfaces only at the next launch or restart;
`hub-wide-grants-move-to-tenter-unaddressed` (decision, round-2 F2) — the closed area keeps its local grants file, accepted by ruling arbiter-r1-9cd3e7 but not recorded as an added entry.
Round 2 converged.
