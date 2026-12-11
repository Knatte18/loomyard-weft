---
round: 2
ledger:
  - key: issue-440-undeclared-dependency-gap
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: peakcontext-subtest-passes-without-fix
    rounds: [1]
    status: resolved
  - key: refunit-readers-treat-unparsed-glyph-as-path
    rounds: [1]
    status: resolved
  - key: clipbytes-unbounded-rune-boundary-loops
    rounds: [1]
    status: resolved
---

Round 1 opened four keys, and round 2 resolved three of them:

- **peakcontext-subtest-passes-without-fix**: the subtest creates `root/src`, so the pre-fix code fails with ENAMETOOLONG and the test now discriminates.
- **refunit-readers-treat-unparsed-glyph-as-path**: the unparsed-glyph guard now lives in `refUnit`, so every reader agrees except the documented comparedScope path behind RefCovers.
- **clipbytes-unbounded-rune-boundary-loops**: both loops in `clipBytes` are bounded.

**issue-440-undeclared-dependency-gap** stays open at LOW, class decision.
The dag edge covers only dependencies that an unparsed ref signals.
Ruling arbiter-r1-963d71 accepts that gap and files board note dag-batcher-run-followup-963d71.
The summary states the gap, and the parent closes the key on that ruling.
