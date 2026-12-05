---
round: 1
ledger:
  - key: knock-off-phrase-literal-in-creelengine
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: old-prefix-post-loses-operator-mention
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: merge-danger-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: legacy-memory-loses-to-stale-knock-off-memory
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings.
F1 (BLOCKING): the knock-off phrase is a second literal in creelengine, so the operator post words belong in one declaration there.
F2 (MEDIUM, design): the relay's mention check reads only the new prefix, so senders on the old text lose the operator mention.
F3 (MEDIUM, consistency): the change description's blast radius `dobby` names less than the diff can break.
F4 (LOW, design): when both state keys hold a memory, the fresher legacy one is dropped.
