---
round: 1
ledger:
  - key: retro-script-reads-tag-records-at-tree-root
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: unmarked-revision-ignores-root-records-in-tree
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: comments-still-say-tree-relative
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised three findings and none gates, so the loop converged.

- `retro-script-reads-tag-records-at-tree-root` (F1): `tools/retro/retro.sh` reads an archive tag's records at the tree's root and so finds none for a subdirectory-anchored tag.
- `unmarked-revision-ignores-root-records-in-tree` (F2): a revision with no anchor marker is read under the hub's current anchor even when its tree holds `_lym` at the root. It is marked `design-wrong` because its fix changes the documented fallback rule.
- `comments-still-say-tree-relative` (F3): comments on fakes, helpers and `childStatusRel` still say tree-relative.
