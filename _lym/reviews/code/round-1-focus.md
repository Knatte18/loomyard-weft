---
round: 1
focus:
  - "configsync cross-module pass (D2): does it run at the head of every ReconcileAll and ReconcileHubWideAt call, before any move, seed or prune, and with SeedDefaults off? Does it expand area entries to leaves, keep the new leaf on conflict, and create an absent new-module file at the right layer?"
  - "File leftovers (D3): tapestry worktree and local files removed once emptied, the hub tapestry.yaml left as a header-only stub, the loom file emptied per the SparseBaseHeader rules, and reconcileDefaultLayer in configcli/hubwide.go removing the stub. Is a second reconcile a no-op?"
  - "hubreconcile walk (D2, D3): do the pass's files and lines reach the hub commit, each worktree commit and the moved-keys notice? Do snapshotConfig and restoreConfig cover every created, rewritten or removed file, tapestry.local.yaml included, so a failed walk restores them?"
  - "Board run_settings and profiles.yaml (D4): configreg.MoveSettings and MoveRunSettings apply the cross-module table before the in-module one; reads move in memory without writing; PrepareRunSettings refuses old names; checkProfiles passes old names yet the profiles set write refuses them; ReinterpretJacquardBlocks leaves out motif and loom.discussion whichever runs first."
  - "Refusals on write (D5) and the F4 amendment: every write path, including recipe setting references, lym config tapestry, loom discussion.<key>, profiles set, and editor saves in the worktree editor path and copyStagedToHub, refuses an old name with the new full key. Default and worktree layers warn on load, and the local layer refuses, each naming the right reconcile command."
  - "Module split (D1, D6): jacquard keeps every tapestry key path, motif holds the discussion block, loom drops it with its move-table entries, and both are registered per-worktree. Does any reader, recipe setting reference, stencil, spec, doc or comment still name tapestry.<key> or loom.discussion.<key>, or read the wrong module? Does the recipe name tapestry stay?"
  - "yamlengine area-move helpers in move.go and the configengine cross-move table: are the null-drop, comment-carry and new-wins semantics correct, and do the paths come from configengine?"
  - "PATTERN-config-layers and PATTERN.md (D7): does the diff land the declared change text, including the Layers rule, the Local files removal and the stub rule? Do key names in messages and docs come from named constants (PATTERN-config-key-names)?"
  - "Test economy and loosened checks: do the new tests keep to the broad walk, configreg, configsync and battencli rows the acceptance criteria list, or add per-case or tautological tests? Is any existing assertion widened or removed without a Loosened-Check trailer?"
  - "Change description and commit messages: does summary.md's merge danger call (door and blast radius) match the diff, which changes config file formats and moves board run_settings? Are Pattern-Departure trailers valid, and does any repository document name the tooling that wrote the change?"
---

Seeded from the decision record's decisions D1–D7, the F4 amendment, and the plan's cards 01–10.
