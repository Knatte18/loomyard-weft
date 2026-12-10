---
round: 1
ledger:
  - key: tenter-mount-inherits-root-persistent-flags
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: overview-dispatch-section-stale-for-tenter
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: lym-package-inits-run-in-tenter-role-processes
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: tenter-mount-non-exiterror-silent
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 opened four keys against the `lym tenter` mount.

- Root flags: -v, --envelope, --json and -h leak into the subtree, so the mount departs from tenter's own flag refusals. The parent either accepts and documents this or reroutes the mount under a flagless host parent.
- docs/overview.md: still describes every command as going through RunRoot with JSON output, and lists no tenter module.
- Package initialisers: lym's run in tenter's re-exec'd role processes, and only the logger's LYM_LOG_FILE open has a visible effect. The parent either accepts and documents this or makes the logger lazy.
- Errors without *ExitError: the mount exits 125 on these without tenter's `tenter: <err>` line. No input reaches this today.

No key is gating, so the loop converged at round 1.
