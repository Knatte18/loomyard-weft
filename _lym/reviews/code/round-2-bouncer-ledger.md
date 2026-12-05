---
round: 2
ledger:
    - key: section5-missing-loaded-files
      rounds:
        - 1
      status: resolved
    - key: brief-overstates-design-works
      rounds:
        - 1
      status: resolved
    - key: d10-differences-incomplete
      rounds:
        - 1
      status: resolved
    - key: session-binary-single-run-vs-cap
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: load-bearing-claims-no-evidence
      rounds:
        - 1
      status: resolved
    - key: trial-writes-real-plugins-dir-updater-on
      rounds:
        - 1
      status: resolved
    - key: login-cleanup-gaps
      rounds:
        - 1
      status: resolved
    - key: killed-run-prints-like-measurement
      rounds:
        - 1
      status: resolved
    - key: proc-environ-statement-wrong
      rounds:
        - 1
      status: resolved
    - key: section5-missing-config-dir-paths
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1's findings F1 to F3 and F5 to F9 are resolved; the review's `prior` list confirms each.
F4 stays open as F11: the Cap says two runs per binary, the session binary ran once per layout, and only the parent can rule between accepting that and allowing a second `launch-flags` run.
Round 2 raises one new BLOCKING design finding, F10: section 5 and the leaves-open list still lack the config-directory paths session 6 looked up under the flags, the same kind of gap as round 1's F1 at paths F1 did not name.
Its fix is spelled out row by row, so it is mechanical.
