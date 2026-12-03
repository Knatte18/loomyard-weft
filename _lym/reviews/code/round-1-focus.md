---
round: 1
focus:
  - "internal/hubevents/configchange.go: list every configengine layer constant and, for each, check whether its file is committed; settle whether the untracked comparison covers exactly the layers that stay off git."
  - "Callers of ConfigChangeDrafts (lym config and hubreconcile's walk, plus any other): trace what each passes as layer, why and actor, and settle whether a machine or local value, or a parse error quoting one, can still reach the committed event record."
  - "Other paths from a machine or local config write to a pushed record (other event drafts, event Why text, records-repository commit messages): settle whether any carries a value of those layers."
  - "ConfigChangeDrafts over configengine.ChangedKeys: check what a change's Key can contain for nested maps, lists or user-named entries, and whether the key text of a machine or local event can itself carry a configured value."
  - "internal/hubevents/configchange_test.go, doc.go and pattern/PATTERN-hub-events.md: check each statement about what an untracked-layer event holds, including the unreadable-file case with no key, against what the code emits."
  - "_lym/landing/summary.md: check its claims against the diff and the code, including that both named writers go through this function, that the withheld-value rows fail on the old code, and the Merge danger door and blast radius."
---

Seeded from the board entry under `## Goal`: a machine or local layer config write is recorded naming only the module, key and layer.
