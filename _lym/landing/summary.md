# Pin trust-free VS Code launches, so task windows open restricted

VS Code trusts a folder only when the operator trusts it or one of its parent folders.
A trusted folder runs its `.vscode/tasks.json` tasks marked `runOn: folderOpen` and applies its restricted workspace settings,
and an agent can rewrite those files in a task worktree.
The aim is that task worktrees open in VS Code's restricted mode and are never marked trusted.

## What changed

- `internal/vscode/launch.go` adds `launchArguments`, which both platforms' `Launch` now use to build the `code` command's arguments.
  It passes the target and the files to open, and no flag.
- `TestLaunchArgumentsCarryNoFlag` pins those arguments exactly,
  so a flag such as `--disable-workspace-trust`, which switches trust off for the whole window, cannot slip in.
- `TestWriteVSCodeConfigCreatesFilesWhenAbsent` now pins the exact key set of the generated `settings.json`,
  so the worktree config carries no workspace trust key.
  The existing seed test already pins that the user directory holds only `keybindings.json` after a seed,
  so no trust state is written beside it.
- `docs/overview.md` states that a task window opens restricted, that the operator declines VS Code's trust prompt for task worktrees,
  and that trusting the hub's or a beam's workspace marks every folder it lists trusted, its task worktrees included.
- The `llm-code-run-unconfined` study's preamble and index entry record path 15 as acted on, with the study still open for the other paths.

## Design decisions

- VS Code 1.149 has no command-line flag or workspace setting that forces restricted mode.
  Its trust state keeps trusted folders alone, inherited by subfolders, and the `security.workspace.trust.*` settings apply only at user level.
  A task window therefore stays restricted only as long as nothing the launcher does trusts it, and that is what the tests pin.
- Task windows keep opening in the operator's own VS Code instance.
  A separate `--user-data-dir` for task windows would have kept the operator's trust choices away from them,
  but it would change the operator's editor setup beyond what was asked.
- The change pins behaviour that already holds, so its tests pass before the change too; it fixes no failing behaviour.
- The prime's and beams' workspace files still list every task worktree, as before.
  Trusting one of them trusts those task folders too; the overview says so rather than changing the workspace files.

## Merge danger

**Door:** two-way
**Blast radius:** ide
