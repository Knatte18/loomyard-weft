# Refuse local config writes in a task worktree until Seed-Child is Done

Issue #378 asks that creating a task worktree never remove a local override written after the worktree appears.
Seed-Child still replaces the whole `<module>.local.yaml` of each module the task's run settings name.
Every run profile names `loom` for every recipe, so a `lym config loom --layer local` override set while the run starts was always lost,
and a `beam` or `drift` override was lost whenever the run settings named that module.

## What changes

- `lym config <module> --layer local` now refuses a write in a task worktree whose run has not passed Seed-Child.
  It reads the board entry the worktree is named for:
  a run status standing at `Worktree-Create` or `Seed-Child` is refused,
  and the message names the row and says to retry once Seed-Child is Done.
  A worktree of no hub, one with no board entry, and one whose entry carries no run status pass, as does a run past Seed-Child.
  The check lives in `refuseLocalWriteBeforeSeedChild` in `internal/configcli/configcli.go`.
- `internal/configcli/doc.go` documents the refusal.
- The Seed-Child paragraph in `internal/battenshed/doc.go`, the `RemoveLocalOverrides` comment in `internal/battenshed/deps.go`
  and the `writeRunSettings` comment in `internal/battenshed/seamchild.go` no longer claim that an override set while the run starts survives.
  They say that the local writes wait for Seed-Child instead.

## Design decisions

- The refusal covers every local-layer write: `--set`, `--unset` and the editor.
  A Seed-Child rewrite loses any of them, not only a `--set`.
- The run's place comes from the producer half of the board entry's run status.
  The board already uses that field to decide when a `run_settings` change reaches a running pair.
  A run stuck at Seed-Child is refused too, since its retry rewrites the same files.
- The board is read through `boardengine.ReadTasks`, which needs no board config and treats an absent board file as empty.
  A worktree outside a seeded hub therefore passes, as before.

## Tests

`TestConfigOverRealHub` gains a step at its end.
It seeds the task worktree's board entry and sets a local `darn` key with the run at `Worktree-Create`, then at `Seed-Child`, then at `Open-Window`.
The first two are refused and leave the file unchanged; the third writes the key.
On the merge base the first two writes succeed, so the step fails there.

## Merge danger

**Door:** two-way
**Blast radius:** config
