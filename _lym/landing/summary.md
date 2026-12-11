# reed: keep launch scripts outside every worktree

reed writes each launched or revived strand's composed line, confinement wrap included, to a launch script, and types a short statement that sources it into the pane.
The pane's shell runs outside every confinement.
The script used to sit at `<anchor>/.lym/reed/launch/<guid>.sh`, inside the worktree.
A confined session can write its own worktree, so it could replace the script between reed writing it and the pane shell sourcing it, and run code outside the confinement.

The scripts now sit under the per-user lym state directory, in `lymdirs.ReedLaunchDirName` (`reed-launch`), one directory per anchor named by the anchor's hash from `standalonestate.Derive`.
`Engine.launchScriptDir` resolves that directory.
Every path that wrote, deleted or cleared scripts goes through it: the launch, the strand removals, the replace and add failure paths, and `Down`.

## Design decisions

- **A directory outside the worktree, not a typed full line.**
  The other fix was to type the whole wrapped line again.
  That brings back the long typed line the source statement replaced, so the scripts move and the pane still shows one short statement.
- **What a session's confinement grants.**
  A session's policy is read from the hub's `_tenter/grants.yaml`, with the worktree passed as a placeholder.
  The shipped tenter templates grant read and write on the work directory and on `~/.claude`, and nothing under the user state directory.
  The hub this change was made in has no `_tenter` directory yet.
  The new directory stays safe while no session policy grants write on it, or on the lym state directory as a whole.
- **One directory per anchor.**
  `Down` removes only its own anchor's directory, and parallel worktrees never share a script path.
- **Resolution failure degrades like a write failure.**
  When the state directory or the anchor's hash cannot be resolved, the launch logs a warning and types the composed line, as it already did when the write failed.
  Script removal logs the failure and returns.
  The control-character refusal still applies to the typed line.
- **Inside a closed area** whose grants do not cover the new directory, the script write fails and the launch types the full line.
  The pane still launches.
- **Old script directories are left alone.**
  An existing `<anchor>/.lym/reed/launch/` from before this change is never sourced again, and the worktree's removal clears it.
- `pattern/PATTERN-lym-files.md` gains a machine-wide state bullet recording why this per-worktree state sits in the user state directory.

## Tests

The launch, cleanup, `Down` and degrade tests resolve the directory through `launchScriptDir`.
`TestLaunchStrandLocked_LaunchScript` also asserts that the script directory lies outside the engine's worktree.
The write-failure tests now block the launch directory itself with a regular file.

## Merge danger

**Door:** two-way
**Blast radius:** reed
