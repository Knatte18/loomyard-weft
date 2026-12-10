---
round: 2
ledger:
  - key: measurement-names-no-command-or-guard-reach
    rounds: [1]
    status: resolved
  - key: before-after-load-gap-unstated-in-study
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: file-ast-per-mode-cache-unpinned
    rounds: [1]
    status: resolved
  - key: recovery-guard-text-walk-no-own-floor
    rounds: [1]
    status: resolved
  - key: empty-prefix-match-widens-go-walk
    rounds: [1]
    status: resolved
---

Round 1 opened five keys. Round 2 resolved four of them:

- `measurement-names-no-command-or-guard-reach`: the Measurements section now names the `lym gate test --gate finalize` command, its tier and its package, and it gives the passed-test counts.
- `file-ast-per-mode-cache-unpinned`: `TestWalk_FileContents` now asks for ImportsOnly first and asserts that the mode-0 tree differs.
- `recovery-guard-text-walk-no-own-floor`: each text walk now has its own floor.
- `empty-prefix-match-widens-go-walk`: `moduleDirsWithPrefix` now fails the test when no directory matches.

`before-after-load-gap-unstated-in-study` is still open. Ruling `arbiter-r1-aa5d67` chose the caveat, which turned the key from a decision into a design gap.
At the reviewed HEAD, neither the preamble `outcome` in `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md` nor the `Outcome:` line of the index entry in `docs/research/README.md` says that the before runs ran beside other test runs and the after runs ran alone.
The finding text gives the exact wording to add, so the fix is `mechanical`.
