# reed: keep launch scripts outside every worktree

reed wrote each launched or revived strand's composed line, confinement wrap included, to `<anchor>/.lym/reed/launch/<guid>.sh`.
The pane's shell runs outside any confinement and sources that file only after its login shell boots.
A confined session can write its own worktree's `.lym`, so it could replace the script in that window and run code unconfined.

The scripts now live under the per-user state directory, in `lymdirs.ReedLaunchDirName` (`reed-launch`), one directory per anchor named by the anchor's hash.
`shuttleengine`'s `guardedPaths` adds that directory, so a session whose confinement grants a write there is refused at start.
Every confined session's start now resolves the per-user state directory too, and fails when it cannot.

## Design decisions

- **Placement over typing the whole line.**
  The fix moves the script rather than typing the full wrapped line into the pane, which keeps the short source statement in the pane.
- **Per-anchor hash.**
  `standalonestate.Hash8` is split out of `derive` so reed can name the anchor's directory without deriving a per-target state directory.
  It normalizes the path the same way, so two spellings of one anchor share one directory.
- **Departure from `PATTERN-lym-files`.**
  A launch script is a worktree's never-tracked state, which the pattern places under `.lym`.
  It goes to the machine-wide state directory instead, because the pane shell sources it outside any confinement.
  `pattern/PATTERN-lym-files.md` gains a bullet stating why, and that a launch script is a plain script replaced by rename, takes no lock, and is no JSON record.
  The commit carries a `Pattern-Departure` trailer.
- **Cleanup.**
  `Engine.Down` and strand removal delete the scripts from the new directory.
  `pairteardown` deletes a gone worktree's script directory once its session has ended by name;
  a failure there logs at Warn and never fails the teardown.
- **Strand GUIDs are checked before they name a file.**
  A GUID is read back from a record a session can edit, so `isPlainFileName` refuses one holding a separator or `..`.
  Such a GUID writes and deletes no script, and its launch types the composed line instead.
- **Degraded launch.**
  When the launch directory cannot be resolved or written, the pane gets the composed line typed in, as before for a write failure.
  The control-character refusal names the way forward that fits the cause.
- **Audit doc.**
  `websterengine`'s severity doc no longer names reed's launch script under `.lym`, and its test row now covers `reed.json` there, with the files created so git reports them ignored.

## Check by hand

- Scripts already written under `<anchor>/.lym/reed/launch/` before this change are no longer read or deleted by `Down`; they stay until removed by hand.
- `pairteardown` resolves a gone worktree's anchor through the records sibling.
  When that is gone too, the scripts of an anchor below the worktree's root stay in the per-user state directory.
- Start a confined session on a machine whose confinement policy grants the per-user state directory, and confirm the start is refused naming `reed-launch`.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle

A mistake in `guardedPaths` refuses every confined session's start, not only reed's panes.
The change also reaches reed's launches and `pairteardown`'s teardown of a gone worktree.
