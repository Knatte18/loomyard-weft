# Config modules motif and jacquard replace tapestry and loom.discussion, moved by a cross-module move table

`motif-jacquard-config` · Task · enhancement, config, reconcile, loom, profiles, fsutil, batten, board, shed, stencil, shuttle, weaver, docs, pattern · draft

Decision record: [Sketch](decision-motif-jacquard-config.md)

Depends on: [`config-version-skew`](design-config-version-skew.md), [`account-registry`](design-account-registry.md), [`landing-halt-fixes`](design-landing-halt-fixes.md), [`loom-stop-races`](design-loom-stop-races.md)

Filed from the Sketch `recipe-config-by-recipe`.

Takes: config-version-skew landed first (the record's added decision), so a build that tolerates unknown modules in settings blocks is deployed before the walk moves profiles.yaml and run_settings. The record's first Acceptance criterion is cut short by a blank line before its paragraph, so the part's record holds only its fixture list; the full criterion continues: After one walk, loads of `jacquard` and `motif` return every moved value, the `loom.local.yaml` values and the flat names included. The hub `motif.discussion.reviewer_fan` keeps its own value, and the hub `motif.discussion.max_bounces` holds the moved one. The worktree's `motif.discussion.model` is `opus`. The worktree and local `tapestry` files are gone, the hub `tapestry.yaml` is a header-only stub, and the hub `loom.yaml` is the header-only base. The worktree `loom.yaml` keeps its other key. `run_settings` and every profile block hold only new names, and no profile's `jacquard` recipe block holds a `motif` module; a second walk changes no file (D1, D2, D3, D4).
Delivers: D1 to D7 whole: the `jacquard` and `motif` per-worktree modules in loomengine and configreg with `tapestry` unregistered and `loom`'s discussion block dropped; the cross-module move table and its pass at the head of every configsync.ReconcileAll and ReconcileHubWideAt call, creating, emptying and stubbing files as D2 and D3 state, inside hubreconcile's snapshot and restore and its commits; reconcileDefaultLayer removing the hub tapestry.yaml stub; MoveSettings and MoveRunSettings applying the table to run_settings and profiles blocks, with in-memory moves on every read and refusals on every write; the layer warnings and the local-layer refusal; every Go reader, recipe setting reference, stencil, spec, doc, comment and PATTERN text on the new names
Exports: the `jacquard` and `motif` config modules and their key constants; configengine's spec field for the cross-module move table and the pass configsync runs over it

The part changes these packages:

- internal/configengine (about 140 changed lines)
- internal/yamlengine (about 100 changed lines)
- internal/configreg (about 410 changed lines)
- internal/configsync (about 510 changed lines)
- internal/hubreconcile (about 300 changed lines)
- internal/configcli (about 130 changed lines)
- internal/runprofile (about 190 changed lines)
- internal/battencli (about 45 changed lines)
- internal/boardcli (about 30 changed lines)
- internal/loomengine (about 520 changed lines)
- internal/loomcli (about 120 changed lines)
- internal/shedrecipe (about 65 changed lines)
- internal/loomrecipe (about 85 changed lines)
- internal/reviewbudget (about 35 changed lines)
- internal/weaverengine (about 10 changed lines)
- internal/shuttleparity (about 10 changed lines)
- internal/seatengine (about 4 changed lines)
- internal/burlerengine (about 4 changed lines)
- internal/shedadapters (about 2 changed lines)
- internal/shuttleengine (about 2 changed lines)
- internal/testkit/envkit (about 2 changed lines)
- internal/beamcli (about 2 changed lines)
- internal/heddleengine (about 1 changed lines)
- contracts/recipes (about 32 changed lines)
- contracts/stencils (about 10 changed lines)
- contracts/specs (about 9 changed lines)
- contracts/orchrole (about 5 changed lines)
- docs (about 42 changed lines)
- pattern (about 10 changed lines)
- PATTERN.md (about 1 changed lines)
