---
format: 5
approved: true
language: go
---

# Plan: recipe-config-by-recipe

Config follows the recipes: the `tapestry` config module becomes `jacquard` with its keys unchanged, and `loom`'s `discussion:` block becomes the `motif` module as `motif.discussion.<key>`.
A cross-module move table, owned by the new module, runs at the head of every reconcile and inside every settings-block move, so every hub base file, worktree file, local file, board `run_settings` entry and `profiles.yaml` block reaches the new names with no operator step and no lost value.
Old names are refused on write naming the new full key, and moved in memory on read.
The cards build the YAML and spec primitives first, then switch the modules and every reader in one card so the tree stays green, then add the refusals, the reconcile pass, the CLI, the walk and the run seed.

## Card Index

1 — yamlengine-area-moves — expand an area entry to a leaf table and move leaves between two documents
2 — configengine-cross-moves — give a spec its cross-module move table and moved-away keys, refused by Set and ValidateLocal
3 — rename-jacquard-files — git mv the tapestry template, Go file and test file to their jacquard names
4 — jacquard-motif-modules — replace tapestry by jacquard and loom.discussion by motif in loomengine, the registry, the block move, runprofile, every reader, recipe, test and doc
5 — jacquard-motif-prose — rename every tapestry and loom.discussion config key in the stencil, spec, orch-role, overview and glossary prose
6 — configreg-old-names — refuse old cross-module names on every write path and move them in the profiles check
7 — configsync-cross-pass — run the cross-module move at the head of every reconcile, leave the old files as D3 says, and state it in PATTERN-config-layers
8 — configcli-old-names — refuse lym config tapestry and an editor save holding a moved-away key, check profile writes for old names, remove the hub stub on the default-layer reconcile
9 — hubreconcile-walk — snapshot and commit every file the pass touches, pinned by one broad tier1 walk test
10 — batten-run-seed-moves — move old names in a run's seed before its checks

## Shared Decisions

- Go identifiers keep their `Tapestry*` names (`TapestryConfig`, `LoadTapestryConfig`, `TapestryConfigSpec`, `Config.WithTapestry`): the hub sets no `language.rename_tools`, so no card renames a symbol, and every module name a reader or message uses comes from `loomengine.JacquardModule` or `loomengine.MotifModule`.
  Only the three files of Card 3 move, with `git mv`.
- `LoadConfig` fills `Config.Discussion` from the `motif` module over the same dirs, as `LoadTapestryConfig` already reads `loom`'s review keys, so every reader of the Discussion values reads `motif` with no change of its own.
- Card 4 holds the module switch, the block move and every reader, recipe, test and Go doc that names an old key, because any part of it alone leaves the tree failing its own tier0 gate: a template without the `discussion:` block breaks every reader and fixture that names it, and a renamed registry module breaks the shipped profiles template until the block move and the template rename land with it.
  The stencil, spec, orch-role, overview and glossary prose carries no such dependency and is Card 5's, so it is reviewed on wording alone.
- Settings blocks move in memory with `configreg.MoveRunSettings` where they are read (`checkProfiles`, a run's seed) and are refused where they are written (`PrepareRunSettings` from the board write, `CheckWrite` from a profiles set, `CheckSettingKey` for recipe references), as D4 and D5 split them.
- The build lands only after `config-version-skew` has landed (decision record, added after Discussion); no card here works around an older build's refusal of a settings block naming `jacquard` or `motif`.
- Dated research records under `docs/research/` and the pre-move test fixtures `internal/configsync/testdata/profiles-flat.yaml` and `internal/loomrecipe/testdata/tapestry-rows-before-motif.yaml` keep their old names: they record past states, and the block move is tested on the first.
- Tier0 budget: Card 1 adds about 0.2 s, Card 2 0.1 s, Card 4 1 s, Card 6 0.2 s, Card 7 0.6 s, Card 8 0.2 s and Card 10 0.05 s, about 2.4 s of the plan's 60 s; Card 9's walk test and Card 8's real-hub subtests are tier1.

## Rename mechanic

1. For a file pair (both sides file self glyphs or paths), run `git mv <old> <new>` FIRST, before any other change to the moved file.
2. Then make ONLY surgical edits (package declaration, imports, identifier
   retargeting) — no unrelated rewrites.
3. A genuinely new file with no predecessor belongs in a separate `Create` card, never folded
   into the `Rename` pair.
4. Never write the relocated file from scratch and delete the original — that loses
   git history exactly as an unstructured create+delete pair would.
5. For a symbol pair, run the hub's structure-aware rename tool the implementer prompt names (`language.rename_tools`), never a text or regex replace, then grep for zero remaining old-name references and confirm the symbol's doc comment opening names the new name.

## PATTERN changes

- `PATTERN-config-layers` — changes: Changing config: layers only via `configengine`; a hub base file holds only tuned units; a meaning change ships a reinterpretation, a key move a move table, across modules too, run by `hubreconcile`; a per-task setting is read only via `dobbyengine`'s lookup up the project chain.
