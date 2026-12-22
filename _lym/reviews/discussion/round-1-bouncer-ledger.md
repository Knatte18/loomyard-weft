---
round: 1
ledger:
  - key: diverged-parent-merged-before-stop
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: git-call-figure-from-other-worktree-run
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d7-goes-unless-group-unsettled
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d11-broad-steps-and-narrow-rows-split-across-parts
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: removal-flow-cannot-observe-run-mail-drop
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: cancel-under-way-rule-loses-its-only-test
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: unreachable-origin-refusal-untested-after-d5
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: acceptance-criterion-omits-tables-d2-keeps
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: l5-filelength-ratchet-edit-not-allowed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: two-d9-removals-have-no-part
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: seed-dropped-set-by-production
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opened eleven keys, none resolved and none recurring.
The review holds the record's approach (extend existing flows, delete in the same part, extract one rule) and finds misleading facts, figures and part boundaries.
The design findings fall in three groups: added flow steps that cannot assert what they claim (diverged parent, run mail), deletions that leave a rule or refusal with no test (cancel under way, unreachable origin, the D7 group), and the source of the git-call figure D12 decides on.
The consistency findings are mostly about which part of D11 owns which edit.
