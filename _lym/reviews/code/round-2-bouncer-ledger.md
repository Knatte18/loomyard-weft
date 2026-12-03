---
round: 2
ledger:
    - key: missing-package-falls-back-instead-of-refusal
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: sent-dependencies-recorded-when-none-sent
      rounds:
        - 1
      status: resolved
    - key: missing-package-subtest-exit-code-untied
      rounds:
        - 1
      status: resolved
    - key: lock-file-never-sole-dependency-scan-input
      rounds:
        - 1
      status: resolved
    - key: nugetfeed-readme-archive-contents-wrong
      rounds:
        - 1
      status: resolved
    - key: dotnet-package-references-doc-names-one-fixture
      rounds:
        - 1
      status: resolved
---
The missing-package behaviour has blocked both rounds:
the diff as reviewed falls back to a local run where the board entry asks for a refusal that names the package and a way forward.
Round 1 left open whether to build the refusal or accept the fallback.
Round 2 reports that the parent ruled it in scope and that no decision record entry accepts the fallback.
It proposes a refusal limited to the NuGet case, with the fallback kept for other dependency errors.
The missing-package subtest pins the fallback, so it changes with the same fix.

The findings on the run record's sent dependencies, the strength of the .NET farm test, the feed README and a constant's doc
are resolved as of round 2.
