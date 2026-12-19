---
round: 1
ledger:
  - key: git-census-target-unmet
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: parent-tips-unread-ancestry-check
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: merge-tree-cache-wider-than-finalize
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: design-wrong
  - key: merge-base-not-shared-per-finalize
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: design-wrong
  - key: gitrepo-doc-changed-path-fallbacks-short
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opened five keys.

- `git-census-target-unmet`: the Done-when asks for a fall of at least 1,000 from 5,058 in `internal/loomcli` at tier1; the branch measures 4,721 and 4,718, and the baseline was not taken on this change's base. Needs the parent's ruling.
- `parent-tips-unread-ancestry-check`: `readAncestry` in `internal/fabricengine/parenttips.go` computes `ahead` even when `behind` is true.
- `merge-tree-cache-wider-than-finalize`: `gitrepo.MergeTree` keeps answers for every caller in the process, and the change description does not say so.
- `merge-base-not-shared-per-finalize`: three Finalize steps each call `MergeBase`, in process.
- `gitrepo-doc-changed-path-fallbacks-short`: `internal/gitrepo/doc.go` lists too few cases that fall back to git.
