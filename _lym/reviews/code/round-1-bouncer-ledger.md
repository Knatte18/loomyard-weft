---
round: 1
ledger:
  - key: nonoprivs-test-cannot-tell-skip-reason
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: rootmode-dotnet-test-doc-omits-nonewprivs-skip
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW findings.
F1 (`nonoprivs-test-cannot-tell-skip-reason`) says the new no_new_privs test checks only that it skipped, so it passes on a host that skips for another reason.
F2 (`rootmode-dotnet-test-doc-omits-nonewprivs-skip`) says a doc comment omits the new skip.
Both fixes are local and spelled out in the finding text.
