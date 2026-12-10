---
round: 1
ledger:
  - key: measurement-names-no-command-or-guard-reach
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: before-after-load-gap-unstated-in-study
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: file-ast-per-mode-cache-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: recovery-guard-text-walk-no-own-floor
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: empty-prefix-match-widens-go-walk
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 opened five keys.

- `measurement-names-no-command-or-guard-reach` (F1, MEDIUM design, gating): `_lym/landing/summary.md`'s Measurements section does not name the `lym gate test` command, its tier or its `--gate` key, and no row shows that the run reached the tier0 `parent-align`/`finalize` guards.
- `before-after-load-gap-unstated-in-study` (F2, MEDIUM decision): the before runs ran under other load and the after runs ran alone. The study preamble in `report.md` and the index entry in `docs/research/README.md` present the fall from about 20 s to 8–9 s as the rank's effect anyway. The parent must choose between adding a caveat and retaking the base runs.
- `file-ast-per-mode-cache-unpinned` (F3, MEDIUM design, gating): `TestWalk_FileContents` does not pin that `File.AST` keeps one parse per mode on the now-shared Files.
- `recovery-guard-text-walk-no-own-floor` (F4, LOW design): the `Exts: [""]` text walks in `norecoverydeny_test.go` and `websterretiredsteps_test.go` have only a floor combined with the Go walk, not one of their own.
- `empty-prefix-match-widens-go-walk` (F5, LOW design): when `moduleDirsWithPrefix` returns nil, `Roots` is empty and `scankit.Walk` scans the whole module.

Every fix is local and the finding text already fixes its result, so each is `mechanical`.
For F2, the parent picks one of two named options and the fixer applies it.
