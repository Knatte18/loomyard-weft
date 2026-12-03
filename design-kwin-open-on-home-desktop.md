# Open a lym window straight on its target KDE desktop

`kwin-open-on-home-desktop` · Task · enhancement, desktop, termwindow · starting · Worktree-Create

## Seen (2026-12-03)

A Konsole window lym opens appears on the active virtual desktop first and is then moved to its target desktop.
`internal/kwinplace` places a window only after it shows:
`Flow.awaitWindow` (`flow.go`) polls KWin until the window appears, then waits for the parent's place, plans the desktop and runs `apply.js`.
The operator sees every new window pop up on the desktop they work on and then vanish to another one.

## Idea

Open the window straight on its target desktop:

- Plan the target desktop before the launch, from the places file and the parent's place, as far as they are known then.
- Load a short KWin script before the launch that listens on `workspace.windowAdded`,
  matches the new window by its pid or its unique title,
  sets its `desktops` (and output) at once, and unloads itself.
  KWin emits `windowAdded` when it manages the window, before its first frame shows, so the window is never seen on the active desktop.
- The grid and the zone snap stay in the present flow after the window shows; only the desktop choice moves before the launch.
- When the target cannot be planned before the launch, such as a parent with no place yet, the present flow stands.

Open point: whether `windowAdded` comes early enough on Plasma 6 Wayland for no frame to show on the active desktop; a short hands-on check answers it.
