# Pacing front-loads each five-hour window by default

Account admission forecast a five-hour window's burn all the way to its reset.
A fresh window therefore admitted few sessions:
an account at 16 % used, four hours from its reset with five sessions running, refused a sixth at a forecast of 103 % against the 95 % target,
and every other run went to an account with no five-hour window.
Room a window still has at its reset, or when the machine is shut down for the evening, is lost,
while room spent early costs at most sessions that wait for the reset near the window's end.

The shipped `claude.pacing.horizon` drops from `5h` to `1h`.
The forecast already counts the burn up to the horizon or the reset, whichever comes first,
so early in a window it now counts only the next hour's burn, and it reaches the reset only in the window's last hour.
A fresh window takes sessions as fast as its limit allows.

With 50 % used, four hours to the reset and 8 points an hour per session:

| | before (`5h`) | after (`1h`) |
|---|---|---|
| first session | 82 %, admitted | 58 %, admitted |
| second session | 114 %, refused | 66 %, admitted |
| sixth session | — | 98 %, refused |
| sixth session, half an hour before the reset | 74 %, admitted | 74 %, admitted |

## Design decisions

- The rule reuses the existing horizon rather than adding a target that varies with the window's age:
  a short horizon capped at the reset is the front-loading rule, and an operator who wants the old spread sets `claude.pacing.horizon=5h`.
- The horizon is one hour, the same span the rates are measured over (`claude.pacing.rate_span`),
  so the burn of the last hour forecasts the next.
- `claude.pacing.five_hour_target` stays at 95 %, a margin for rates that underestimate the coming hour.
- The `window_room` pick factor divides by the horizon, so its scores grow up to fivefold relative to `weekly_spend`.
  It already outweighed `weekly_spend` in typical readings, and an account that admits still ranks above one that refuses.
- The seven-day window's forecast also reaches only the horizon; it orders accounts and refuses no session short of its limit.
- Removing the interim machine-layer overrides (`claude.pacing.horizon=2h`, `claude.pacing.five_hour_target=100`) is a machine-configuration step outside this repository,
  left to after the merge.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
