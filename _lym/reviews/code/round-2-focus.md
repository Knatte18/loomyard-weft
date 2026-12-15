---
round: 2
focus:
  - "internal/shuttleengine/claudeengine/claudeengine.go (Prepare, around the recordLaunchLogin call) and internal/shuttleengine/loginrenew.go (RenewLogin): for a confined launch, which token digest does the run record as the held login, and does RenewLogin's refused-again comparison then run against the real login's token? Settle whether a provider-refused real token that is unchanged can still restart the session in a loop instead of reaching the refused-again error."
  - "internal/shuttleengine/tenter.go (prepareLaunch, launchConfined, launchWithTenter), relaunch.go (relaunchForReprompt) and open.go (Open): is the tenting switch read once per launch, so that the confined flag and the decision to wrap in tenter cannot disagree if the switch flips between them?"
  - "Docs and comments touched by moving `lym claude login` outside tenter and adding the claude-tent directory (docs/overview.md near the tenting switch, pattern/PATTERN-tent-git-writes.md, pattern/PATTERN-lym-files.md Machine-wide state, the Prepare and OpenLaunch doc comments in claudeengine.go and command.go, internal/shuttleengine/loginreplaced.go, and the Merge danger section of _lym/landing/summary.md): does each state what the code now does?"
---

Focus for round 2 follows the open keys of round 1.
