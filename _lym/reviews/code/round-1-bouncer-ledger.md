---
round: 1
ledger:
  - key: bolt-pull-pruned-upstream-swallowed
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: exported-reads-build-no-reader
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: status-cache-phase-bound-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-push-side-read-misstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings, all open.
F1 (`bolt-pull-pruned-upstream-swallowed`): `readUpstream` now reads through `Repo.Upstream`, which swallows a pruned tracking ref that `UpstreamSHA` reported as an error.
F2 (`exported-reads-build-no-reader`): `parentHoldsTaskWorkAt` and `HeadContains` still read HEAD and refs through their own handles.
F3 (`status-cache-phase-bound-untested`): no test makes the tree dirty during merge's wait, so the status cache's phase bound is unpinned.
F4 (`summary-push-side-read-misstated`): the change description misstates when the classified push reads its side.
