---
round: 2
focus:
  - "internal/shuttleengine/claudeengine/forecast.go orchWeekRate: does every launch whose kind is an orch role, including numbered strands such as orch-2, count toward the orch rate, using the same matcher (agentname.MatchesRole with agentname.RoleOrch) the other orch checks in the repository use? Check that a test row covers a numbered orch launch."
  - "internal/shuttleengine/claudeengine/forecast.go orchWeekRate: where does the wall-time denominator start, and does an orch that started recently on a busy account get its need measured over its own span rather than diluted by earlier hours? Check that the doc comment states the start."
  - "_lym/landing/summary.md Merge danger section: does the door call agree with the diff, which changes what the config setting claude.pacing.orch_reserve means (a fixed hold limit before, a least limit under a forecast one now)?"
---

Focus covers only the changed text; the settled remainder is not re-reviewed.
