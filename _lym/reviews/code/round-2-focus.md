---
round: 2
focus:
  - "internal/slackengine/turnend.go TurnEndPath and its callers in internal/slackcli/hook.go (replyHook, endTurn): on an area hub, can the turn-end hook running inside the orch's tent read and write the turn-end file at its new location, given the area ruleset grants in internal/areaengine/ruleset.go and the guarded paths in shuttleengine? Settle whether any orch reply still fails before posting, at level off included."
  - "Comments and docs that describe where the turn-end file lives (TurnEndPath doc comment, TurnEndsDirName in internal/slackengine/geometry.go, internal/slackcli/doc.go, _lym/landing/summary.md): do they all agree with the code's actual placement?"
  - "internal/dobbyengine/operatorposts.go trackOperatorPosts: is Fail/Recover on the slug+\"|operator-post\" key called once per slug per check, so a failure is logged once per episode as the doc comment says?"
  - "internal/slackengine/knockoffthread.go and internal/creelengine/slackpost.go: is there one definition of how a posted knock-off header's first line is normalised (mention drop, Slack unescape, trim)?"
---
