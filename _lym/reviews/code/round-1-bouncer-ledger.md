---
round: 1
ledger:
  - key: loosened-check-trailer-unmeasured-cause
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: redirect-key-comment-unless-clause-attachment
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round. The review approved the diff and raised two non-gating consistency findings.

- `loosened-check-trailer-unmeasured-cause` (F1): commit c6524c1f's `Loosened-Check:` trailer argues its cause from git semantics. The review asks for a measurement in a throwaway repository, recorded in a new commit.
- `redirect-key-comment-unless-clause-attachment` (F2): the added comment sentence in `internal/burlerengine/cluster.go` and `doc.go` needs its "unless" clause moved to the clause it qualifies.
