---
round: 2
focus:
  - "internal/shuttleengine/claudeengine/forecast.go fitRefusal: settle whether any session, on an empty and idle account, can still be refused in every window forever, so that waitForAccountRoom never exits."
  - "internal/shuttleengine/claudeengine/launchroom.go ReserveLaunchRoom: settle whether a run's first launch with a known expected session time is judged by the fit check, and whether docs and the doc comment agree with the code."
  - "internal/shedrun/usagehistory.go AppendSessionSpan: settle whether a history file that fails to decode is repaired, and whether the repair can lose valid data or race a concurrent append."
---

The focus names where to look; it is no cap on severity.
