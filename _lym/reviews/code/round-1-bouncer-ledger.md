---
round: 1
ledger:
  - key: issue-440-undeclared-dependency-gap
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: peakcontext-subtest-passes-without-fix
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: refunit-readers-treat-unparsed-glyph-as-path
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: clipbytes-unbounded-rune-boundary-loops
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 opened four keys:

- **issue-440-undeclared-dependency-gap** (F1): the new dag edge orders cards only around an unparsed glyph ref. A data dependency that no ref expresses, like card 6's measured figures, still gets no edge and no plan check. The parent must choose between accepting the gap and filing a plan-format change as a new task. Either choice changes a decision, so its fix is `design-wrong`.
- **peakcontext-subtest-passes-without-fix** (F2, gating): the new subtest of `TestPeakContext` in `internal/batcher/estimate_test.go` runs under an empty temp root. The old code's open fails there with ENOENT on the missing `src` directory, so the subtest passes without the fix. The fix is to create `root/src` first, and the review states it exactly, so it is `mechanical`.
- **refunit-readers-treat-unparsed-glyph-as-path** (F3): only `RefFile` guards against an unparsed glyph. `RefScope`, `targetDir` and `seedByPath`, which all go through `refUnit`, still read the glyph as a path. The fix is to move the guard into `refUnit`.
- **clipbytes-unbounded-rune-boundary-loops** (F4): the head and tail loops in `clipBytes` (`internal/weaverengine/run.go`) need bound checks.
