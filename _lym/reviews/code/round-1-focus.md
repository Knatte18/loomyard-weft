---
round: 1
focus:
  - "internal/gatecli/farmlacking.go and pair.go: does pair write the lacking-package list into the farm directory when packages are lacking, and clear it once nothing is lacking, including on every pair exit path (failure, no-op re-pair)?"
  - "internal/gatecli/run.go and runparentlock.go: the gate call now warns, naming the setup script, while the hub is paired and the farm machine lacks packages. Check the warning fires only in that state, and that the run.go extraction into runparentlock.go changed no behavior."
  - "internal/lymdirs/dirs.go and pattern/PATTERN-sole-parsers.md: is the new file path defined in one place, and does the PATTERN change match the new parser or reader?"
  - "internal/gatecli/farm_test.go and pair_integration_linux_test.go: do the new tests check the written file, the clearing, and the warning, rather than only that code ran? Is the test count in proportion?"
  - "docs/gate-farm.md and farmdoc.go: do the docs and doc text agree with the new behavior and name the same file and setup script as the code?"
  - "Scope against the goal: the decision record's Scope and Decisions sections are empty, so judge the diff against its Goal paragraph. Does the diff stay within it, and is the extraction in run.go part of that goal?"
---

The decision record has only a Goal and no plan, so the seed focus is the goal's three parts: write, clear and warn. The other entries cover the unrelated run.go change, the shared path constant and tests and docs.
