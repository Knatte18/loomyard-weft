---
round: 1
focus:
  - "Lost contracts and reasons (D6): in the longer comment deletions under internal/fabricengine, among them destroy.go, junction.go, mergelifecycle.go, refscanner.go, commitweftpaths.go, clone.go, remove.go, add.go and pushclassified.go, does any function lose a contract its name and signature leave open, or a non-obvious reason such as lock order, a race window, containment or a destructive check?"
  - "Accuracy of rewritten comments: does every shortened or merged comment in internal/fabricengine still state what the code at HEAD does, with its conditions, exceptions and subject intact, and with no sentence left truncated, dangling or attached to the wrong declaration?"
  - "Leftover rule detail (D6 acceptance): do comments that survive in internal/fabricengine still restate verb rules that internal/fabriccore decides, or narrate steps or history? Settle this across the whole package, including files the diff changes only lightly or not at all."
  - "doc.go (D6): read internal/fabricengine/doc.go at HEAD against the code. Does it document only the package, cover the reader, the runner registry, the guard and lock placement and the seams, and state each correctly? Check the claims on destroy.go being the one destructive file, which files call gitexec or gitrepo.New, lock exclusivity, and the required and optional seams."
  - "Pointers into removed package-doc text: do comments, docs, PATTERN background files, test allowlist reasons or test messages anywhere in the repository still point at a doc.go section or statement the diff removed, including the references in docs/overview.md and tools/sandbox?"
  - "PATTERN entries (D10): check PATTERN.md against the declared changes, and read pattern/PATTERN-fabric-core.md and pattern/PATTERN-gitrepo-client-boundary.md whole. Do the backgrounds take D2, D3, D4 and D7, drop the two rules D10 names, keep no rule that a narrow engine test stays, and match the code at HEAD?"
  - "No code change: apart from comments, does the Go diff change anything that affects behaviour or tooling, such as a directive or build-constraint comment, a marker comment a test or tool parses, struct field order or tags, or a string literal?"
  - "Change description: check each claim in _lym/landing/summary.md against HEAD, including the line figures for doc.go and the package (the range holds a later line-breaking commit), the statement about which non-comment lines were touched, that every exported symbol and file header keeps its comment, and the Merge danger call."
---

The diff is mostly comment deletion, so the main risks are lost or distorted information, leftover rule detail,
and text elsewhere that still depends on what was removed.
