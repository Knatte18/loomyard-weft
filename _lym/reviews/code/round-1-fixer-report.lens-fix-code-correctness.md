```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of this round's change set.

One finding.

**MEDIUM: `internal/reedcli/window.go#handTerminalWindow`, the new `ConfigDirs(l).Board == ""` branch (F9)**
Under placement, a git checkout that belongs to no hub now runs no window command at all.

- **Concrete input:** `lym reed window /x/plainrepo` on a KDE session that passes `PreLaunch`. `plainrepo` has `_lym/config/desktop.yaml` naming `window_command`, and `/x/_bolt` does not exist.
- **Trace:** `open` returns `placing=true`. `handTerminalWindow` returns nil at the new branch. In `windowCmd`, `placing` stays true, so `if !placing { place(dir) }` is skipped. No child was started either.
- **Why the command is real:** `ConfigDirs` leaves `Board` empty and keeps `Anchor`. `configengine.load` then takes `baseDir = Anchor`, and a standalone worktree base holds the full template (`internal/configengine/doc.go:18,51`), so it can set the command.
- **Before this fix:** the spawned child resolved that checkout and ran `AfterPlacement` with those dirs, so the command ran. Without placement, `placeTerminalWindow` runs it too.
- **What it contradicts:** the verb's help names SIGTERM as the only case under placement with no window command.
- **Not covered by the test:** `PlainRepository` asserts only that `handTerminalWindow` returns nil and writes nothing.
- **Direction:** keep "nothing handed", but have the caller fall back to `placeTerminalWindow` when nothing was handed for lack of a hub.

I found no other defects in the rest of the changed code, tracing `unload` and `LeftoverScriptError`, `Settle` and `updatePlaces`, `HomeGone`, `Minimized`, the anchor fallback, `ownGroup`, `filepath.Abs` and the added tests. The tier3 contract test changes were traced by reading only.

Tool calls: one `grep` of `internal/configengine/layers.go` and `doc.go`, to see whether a standalone base layer may set a machine key; my context did not show it.
