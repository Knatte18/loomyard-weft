---
round: 2
focus:
  - "In `internal/reedcli/barpush.go` (`runBarPush`, `barRoster`) and `internal/reedengine/barstate.go` (`PushBarState`): does a session killed and booted again under the same name, or a tmux server rebooted while the watchdog lives, get `@lym_slack_state`, `@lym_autonomy_state` and `@lym_sync_status` set again?"
  - "In `internal/reedcli/barpush.go`: how long after the discovery loop enters a session into the roster does its first push happen, when the push timer is backed off to its ceiling?"
  - "In `internal/reedengine/buttonrow.go` (`composeButtonRowLocked`, `pinButtonRowLocked`) and the click lines in `panebin.go`: in a prime or beam session with no action-row buttons, does every drawn toggle's click run in the right directory?"
---
