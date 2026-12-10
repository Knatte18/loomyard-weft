# Load the orch's skills in the reload after every compaction

After a compaction, the orch watcher's reload sequence went from the plugins reload straight to the resume pointer.
It skipped the skills step on the premise that a compaction keeps the session's skills.
In practice the compacted orch session did not follow its skills afterwards.
A load request carried as compaction-hook context text was not acted on either.
Only a typed user turn asking for the load works.

The reload now runs the same steps after every compaction as after `/clear`:
plugins, the skills step with its optional retry step, then the pointer.
That covers a compact cycle the watcher runs and a compaction the session made on its own.

## Changes

- `internal/orchengine/watcher.go`, `watcher_compact.go`: `startReload` no longer takes a skip-skills flag.
  `reloadStep` and `tickResuming` always move from the plugins step to the skills step;
  an empty skill list still goes straight to the pointer.
- `internal/orchengine/state.go`: the `ReloadSkipsSkills` field (`reload_skips_skills`) is removed.
  A state file that still holds the key reads as before, since unknown keys are ignored.
- `internal/orchengine/doc.go`: the reload-sequence section describes the skills step after both entry points.
  It also states that a `/compact` the operator types is found and reloaded like an auto-compaction.
- The comments in `contracts/stencils/orch/orch-template-reload.md` and `contracts/orchrole/orch-role.md` no longer claim a compaction keeps the skills.

## Design decisions

- **One skill list, one message, one check.**
  The skills step sends creel's `load-skills` command with the watcher's skill list.
  That list comes from the orch role's entry in `agents.yaml`, the same list the orch's launch loads.
  Creel types it through shuttle's `LoadSkills`, which sends the engine's `SkillLoadMessage`, the line every starting run gets.
  The watcher classifies the turn with the engine's `ClassifySkillLoad`, as for a clear.
  No second list or message was added.
- **A typed `/compact` needs no new code.**
  The idle path finds a compaction from its transcript boundary, whatever started it.
  A manual `/compact` writes the same boundary, so the next turn end after it starts the same reload, skills included.

## Tests

- `TestCompact_CycleReloadsPluginsSkillsThenPointerNamingTheNote` (renamed) asserts that a watcher-run compact cycle queues the skills step after the plugins.
  It also asserts the calls are the plugins reload, the skills load and the pointer.
- `TestWatcher_AutoCompactionReloadsPluginsSkillsThenPointer` (renamed) asserts the same for a compaction found in idle.
- `assertReload` now always expects the skills load.
  The two hook-delivered-pointer tests drop their skill list, since they pin the pointer's delivery mark and not the skills step.

## Merge danger

**Door:** two-way
**Blast radius:** orch
