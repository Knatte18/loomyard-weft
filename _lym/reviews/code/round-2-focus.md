---
round: 2
focus:
  - "internal/shuttleengine/claudeengine/accountenv.go (accountLaunch) and command.go (OpenLaunch and the wrap form): in each launch form, inside an area with and without an absolute LYM_STATE_HOME, which processes get XDG_STATE_HOME, and does any lym call or the pane shell end up using the area's claude-state?"
  - "internal/testkit/tmuxkit (clearing LYM_STATE_HOME) and internal/areacli (the supervisor handing the host's state base to area processes as LYM_STATE_HOME): would a test fail if either step were removed?"
  - "internal/areacli/start.go (makeAreaWriteDirs) and the mkdirBeneath helper it uses: what mode do write-grant directories, new or already existing, end up with, and do other callers of the helper behave as before?"
---
