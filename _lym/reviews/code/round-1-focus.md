---
round: 1
focus:
  - "Reach of the moved XDG_STATE_HOME: `accountenv.go` exports it on the launch line and in the pane statement. The board entry asks for a setting only Claude's process sees. Settle which processes inherit it (the pane shell after Claude exits, the session's tools, hooks, nested launches, other providers) and whether any of them is affected."
  - "lym's own state lookup: settle whether every lym read of per-user state, in any package or script, goes through `standalonestate` and so prefers LYM_STATE_HOME, or whether some path still reads XDG_STATE_HOME itself (claude-accounts and the hub registry included)."
  - "LYM_STATE_HOME inside the area: trace how it reaches every area process (supervisor, tmux server, panes, shells, `env_keep`, an area already running across a binary upgrade), and whether the base it names matches the one the area's derived grants and geometry were computed from."
  - "Tests run inside an area now see LYM_STATE_HOME, which wins over XDG_STATE_HOME. Settle whether every test that isolates state by setting XDG_STATE_HOME or HOME is covered by the `tmuxkit` clearing, or can write the host's real lym state."
  - "`makeAreaWriteDirs` in `areacli/start.go`: check symlink and file-in-the-way handling, ordering against the rest of the start, and behaviour for a grant path equal to or escaping the area directory."
  - "Grant list against launch: `claude-state` is named both in `template.yaml` and in `stateHomeAreaDirName`. Settle what happens when a hub replaces or removes the `claude-state-home` grant, and for a hub whose area has not restarted since the upgrade."
---

Seed focus from the board entry's design points and the diff of the review range.
