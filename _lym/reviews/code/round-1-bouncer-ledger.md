---
round: 1
ledger:
  - key: blast-radius-understates-resume-sweep
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: other-starts-sweep-resume-run-dir
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
---

Round 1 raised two LOW findings and nothing gating.

- `blast-radius-understates-resume-sweep` (F1): `## Merge danger` in the change description names `orch`, while the sweep keep applies to every shuttle start that resumes a run directory.
  The review proposes `shuttle`.
- `other-starts-sweep-resume-run-dir` (F2): only the resuming start's own sweep keeps the named directory, so another start's sweep can remove it earlier.
  The result is the behaviour from before the diff.
  The review offers accepting the gap or building a keep that lasts until the resume, and leaves the call to the parent.
