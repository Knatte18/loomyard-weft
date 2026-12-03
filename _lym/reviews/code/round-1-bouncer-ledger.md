---
round: 1
ledger:
  - key: missing-package-falls-back-instead-of-refusal
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: sent-dependencies-recorded-when-none-sent
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: missing-package-subtest-exit-code-untied
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: lock-file-never-sole-dependency-scan-input
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: nugetfeed-readme-archive-contents-wrong
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: dotnet-package-references-doc-names-one-fixture
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round.
The blocking item is the missing-package behaviour:
the diff falls back to a local run where the board entry asks for a refusal that names the package and a way forward.
The review leaves the choice between building the refusal and accepting the fallback to the run's parent.

The other findings concern the run record's sent dependencies, how tightly two parts of the .NET farm test prove their claims,
and two inaccurate descriptions, in the feed README and a constant's doc.
