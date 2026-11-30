---
round: 1
focus:
  - "Migration reach: which persisted places can still hold `unattended` after one hub walk (hub beam.yaml, profiles.yaml, board entries' run_settings, board default layer, worktree and local beam.yaml, run or orch state, recorded halt notices, local values, seed records), and what does the new binary do on reading each one that `internal/dobbyengine/reinterpret.go` neither rewrites nor flags?"
  - "Walk ordering and markers: trace `internal/hubreconcile` and `internal/configreg` to settle whether `beam-autonomy-full` and `profiles-autonomy-full` run before any load or value check that refuses `unattended`, including on a hub that has not yet run the earlier reinterpretations, has no beam.yaml, or has a sparse or locally overridden one."
  - "`flagRetiredValues` now skips keys absent from the replacement map and also reads `autonomy`: for every existing caller, are the flags and the returned `pullRequestFiles` unchanged, and does `retiredMeaning` give correct text for each key that can reach it?"
  - "`RenameRunSettingsValues` iterates maps over two rename sets: check mutation, the order of the returned lines, non-string values such as YAML booleans, and what happens to an entry the run's board lock or an active run holds."
  - "Mixed builds across machines: the rewrite writes `full` into shared hub files and board entries that an older build refuses. Check this against what the template comment, the change description and its `## Merge danger` door and blast radius claim."
  - "Completeness of the rename against the amended entry ('everywhere': config value, code names, stencils, orch role texts, docs, glossary): look for identifiers, test names, messages and texts that still name the level `unattended`, separating them from the plain 'no operator present' sense, and judge the choice to leave docs under `docs/research/` unchanged."
  - "Scope: does any change in the diff go beyond a mechanical rename plus what it needs to carry a hub across, including the glossary's wording of both autonomy lines?"
  - "Repository rules: check the diff against PATTERN.md and `pattern/` for what a config value rename or a new reinterpretation requires, including docs that must land with it."
  - "Test coverage: is the `profiles-autonomy-full` and `beam-autonomy-full` behaviour covered through the walk, and does each renamed or reshaped test still check what its name and doc comment state?"
---

Seeded from the decision record, the diff's file list, the change description, the main source diffs and a search for the old name.
No finding has been judged.
