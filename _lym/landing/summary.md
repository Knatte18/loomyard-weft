# config: refuse a local write in a task worktree until Seed-Child is Done

A local override set before a run had passed Seed-Child could be silently lost in these cases:

- it landed after Seed-Child had looked for the module's `<module>.local.yaml`, finding none or an older one,
  and before Seed-Child wrote that file;
- it went into a file Seed-Child had made, and a later Call of the row rewrote or removed that file.

An override already in a file another writer made when Seed-Child reads it is kept, its keys winning over the run settings.
In `internal/runprofile/template.yaml` the blocks for recipes other than motif name loom,
so a run seeded from them writes the loom file.

`lym config <module> --layer local` now refuses `--set`, `--unset` and an editor save in a task worktree
whose run stands at Worktree-Create or Seed-Child.
The refusal names the row and says to retry once the Seed-Child row is Done.

The comments in `internal/battenshed` drop the claim that an override set while the run starts survives,
and say that a key set after an earlier Call in a file Seed-Child made is lost.
`internal/configcli/doc.go` documents the refusal.

## Design decisions

- Seed-Child's key-by-key laying of the run settings under another writer's file is unchanged.
  The cases above, which it does not protect, are closed by refusing the write.
- The refusal covers every module, whether or not the task's run settings name it.
- The run's place is read from the run status of the board entry the worktree is named for.
  A worktree outside a hub, one with no board entry, and one whose entry carries no run status are not refused.
- A board that cannot be read refuses the write, and the error says to repair the hub board and retry.
- The state half of the run status is ignored, so a run halted at Seed-Child is refused too.
  A local file that has to be corrected there cannot be changed through `lym config`.
- Only `lym config` is guarded; a direct edit of the file is not.

## Merge danger

**Door:** two-way
**Blast radius:** configcli
