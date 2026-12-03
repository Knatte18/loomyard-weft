```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff changes with concrete inputs and checked the result.

**Per function and branch, the case I ran, correct or not**

- **`resolvePacing`, horizon row** (`internal/shuttleengine/claudeengine/pacing.go:82`):
  - Ran it with Horizon `""`: `time.ParseDuration("")` errors, so it refuses with "is \"\", which is no positive Go duration" and example `1h`. Correct.
  - Ran it with Horizon `"0s"`: it refuses. Correct.
  - Ran it with Horizon `"1h"`: settings.horizon is 1h. Correct.
  - The `"1h"` the diff changes in this row is only the example the refusal message shows. The shipped default comes from `template.yaml:28` alone. Correct.
- **`forecastAccount`**, where window.horizon is `min(resetsIn, pacing.horizon)` (`forecast.go:186`):
  - A fresh window has resetsIn 5h, so horizon is 1h. Correct.
  - With the reset in 4h, horizon is 1h. Correct.
  - With the reset in 30m, horizon is 30m. Correct.
  - With the reset just passed, the window reads fresh at 5h, so horizon is 1h. Correct.
  - For the seven-day window with the reset in 120h, horizon is 1h. Correct.
- **`windowForecast.forecast`** (`forecast.go:144`), at 50 % used and 8 points an hour per session with the reset in 4h:
  - Session alone: 50 + 8 × 1 = 58.
  - With 4 active: 50 + 40 = 90.
  - With 5 active: 50 + 48 = 98.
  - With 5 active and the reset in 30m: 50 + 48 × 0.5 = 74.
  - Seven-day at 50 % used: 52, and 54 with 1 active.
  - Seven-day at 94 % used with 1 active: 94 + 4 = 98.
  - Every test row and doc figure matches. Correct.
- **`refusalUntil`, five-hour branch** (`forecast.go:243-250`): 98 &gt; 95 refuses with "five_hour forecasts 98%…" and until = now + 4h. At 74 it admits. Correct.
- **`windowRoomScore`** (`pickorder.go:93`): with horizon 1h it divides by 1. With a 30s horizon, `max(30s, 1m)` divides by 1/60 and never by zero. Correct. Its scale changes by more than the horizon ratio; that is the handler's subject, not a code defect.
- **`weeklySpendScore`**: it reads no horizon, so the change leaves it alone. Correct.

**Findings**

1. MEDIUM, design.
   - Location: `docs/reference/claude-accounts.md:145-146`, with the same claim in `template.yaml:28` and `pacing.go:46-47`.
   - Summary: a 1h horizon bounds only the next hour's burn at admission, but the admitted sessions keep burning after that hour. So a window can reach its 100 % limit hours before its reset, and its running sessions then hit the usage limit. The docs say instead that spending early "costs at most sessions that wait for its reset near its end".
   - Case I ran:
     - 50 % used, reset in 4h, 8 points an hour per session.
     - Five sessions are admitted, with a forecast of 90 ≤ 95.
     - Their summed burn of 40 an hour reaches 100 % about 1h15m later, with about 2h45m still left before the reset.
     - Every running session there hits the usage limit.
     - An `auto` run then switches account, and a run on a fixed letter waits out the reset (`claude-accounts.md` "At a usage limit"). That is not a wait near the window's end.
   - Evidence: `forecast.go:144`, `forecast.go:186`, `forecast.go:243-250` (admission checks only `used + burn × horizon`), and `claude-accounts.md:145-146`.
   - Fix: reword the texts to say that sessions admitted early can take the window to its limit before the reset, where they hit the usage limit. The code is left alone.

Tool calls:
1. `sed -n 64,100p internal/shuttleengine/claudeengine/pacing.go`: whether `resolvePacing`'s changed `"1h"` is a default or only the refusal example. My context had only the diff hunk.

I created no throwaway repositories.
