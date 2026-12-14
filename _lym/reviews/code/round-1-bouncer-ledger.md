---
round: 1
ledger:
  - key: farm-whole-run-memory-unmeasured
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: dwarf-share-comment-overstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: missing-root-cause-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: linker-candidates-unreported
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 (review verdict APPROVED) raised four findings and no design-class or BLOCKING one.

- The goal's whole-run bound of 4096 MB is shown only by a local run at GOFLAGS `-p=4`; the farm's `-p=16` case is unmeasured, and the change description gives an estimate instead.
- The comment at `cmd/lym/crosscompile_test.go:53` calls DWARF the largest share of a link's memory, against figures that put it at about a fifth.
- No commit in the range carries a `Root-Cause:` trailer.
- The change description accounts for two of the five linker candidates the goal names, and omits three.
