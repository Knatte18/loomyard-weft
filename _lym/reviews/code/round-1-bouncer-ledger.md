---
round: 1
ledger:
  - key: ungated-sentence-covers-gated-executors
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: ungated-categories-miss-primitives
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: ungated-doc-comments-name-no-guard
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: named-guard-not-held-on-every-path
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: other-texts-state-universal-four-checks
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 reviewed a change to one pattern file that states the gate's scope and the rule for ungated primitives.

- `ungated-sentence-covers-gated-executors` (review F1) is the only gating item: the sentence names a whole category where only a subset is ungated.
- `ungated-categories-miss-primitives` (F2): the categories leave out some ungated writers and removals.
- `ungated-doc-comments-name-no-guard` (F3): `removeStageIndex` and `removeTentFile` doc comments do not name the guard the bullet says they name.
  The finding also touches the change description's claim that no code needed to change.
- `named-guard-not-held-on-every-path` (F4): `unstageTree` and `removeStageDir` each have a caller that does not hold the named lock.
- `other-texts-state-universal-four-checks` (F5): `internal/fabricengine/doc.go` and `pattern/PATTERN-fabric-core.md` still state the universal four-check claim.
