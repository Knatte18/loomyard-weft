---
round: 2
ledger:
  - key: tenter-mount-inherits-root-persistent-flags
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: overview-dispatch-section-stale-for-tenter
    rounds: [1]
    status: resolved
  - key: lym-package-inits-run-in-tenter-role-processes
    rounds: [1, 2]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: tenter-mount-non-exiterror-silent
    rounds: [1]
    status: resolved
---

Round 1 opened four keys against the `lym tenter` mount, and the parent ruled on both decisions. It accepted that the root flags reach the subtree, and that package initialisers run in the role processes, on condition that both are documented.

- Root flags: the decision was settled as accept-and-document. Round 2 found that the documentation had not landed: the pattern section, the landing summary and the annotation's doc comment still claim every flag is tenter's. The key is now a mechanical `consistency` fix whose text the review spells out.
- docs/overview.md: resolved. The overview now describes the tenter dispatch, which skips RunRoot, the envelope and the sweep and exits through ExitStatus, and it lists the tenter module.
- Package initialisers: the decision was settled as accept-and-document. The one-line note in the pattern section's `Mounted tenter command` subsection is still missing, so this too is a mechanical `consistency` fix.
- Errors without *ExitError: resolved. The mount now prints a `lym tenter: <err>` line, as tenter's main does.

No key is gating, so the loop converged at round 2.
