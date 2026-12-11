```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposed change to `_lym/landing/summary.md` (fix-proposal lens).

**LOW**
- **Changed text:** `_lym/landing/summary.md`, `## Design decisions`, the eight new lines from "lym names every Remote Control session it starts:" to "is one place it may have come from."
- **Summary:** the proposed replacement drops the only mention of the Remote Control session list, so the text no longer says why Remote Control bears on the title.
- **Evidence:** the removed sentence read "...a Claude Code screen that does not read the session's recorded name, such as the Remote Control session list." The new text goes from "would be guesswork." straight to how lym names Remote Control sessions. It never says that such a session's name is what a Claude Code screen shows as a title. A reader without the review cannot tell why lym's naming matters, or why a session "which lym does not name" would be a candidate source. One clause naming the session list as the screen in question would close this.

No other breakage found. The naming claim holds in the code I read:
- `launchRemoteControlName` returns "" when it cannot form a name, so no `--remote-control` is passed.
- The only other producers of remote control are the two launch builders and the typed `/remote-control <name>`.
- `RevivalFilter` only keeps or strips the stored, named argument.

Tool calls:
1. Grep over `internal` for other remote-control starters: my context only had searches limited to specific files and symbols.
2. Read `internal/orchengine/revival.go`: call 1 showed it rewrites `--remote-control`, and my context did not hold the file.

No throwaway repository created.
