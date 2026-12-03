# Pacing front-loads each five-hour window by default

Account admission forecast a five-hour window's burn all the way to its reset, so a fresh window admitted few sessions.
In one observed case, an account at 16 % used, four hours from its reset with five sessions running,
refused a sixth at a forecast of 103 % against the 95 % target, and other runs went to another account.
Room a window still has at its reset, or when the machine is shut down for the evening, is lost.

The shipped `claude.pacing.horizon` drops from `5h` to `1h`.
The forecast already counts the burn up to the horizon or the reset, whichever comes first,
so early in a window it now counts only the next hour's burn, and it reaches the reset only in the window's last hour.
The trade-off is that a window spent early can reach its limit before its reset,
and its running sessions then meet the usage limit.

With 50 % used and 8 points an hour per session:

| case | before (`5h`) | after (`1h`) |
|---|---|---|
| first session, four hours to the reset | 82 %, admitted | 58 %, admitted |
| second session, four hours to the reset | 114 %, refused | 66 %, admitted |
| sixth session, four hours to the reset | 242 %, refused | 98 %, refused |
| sixth session, half an hour to the reset | 74 %, admitted | 74 %, admitted |

## Design decisions

- The change reuses the existing horizon instead of adding a target that varies with the window's age.
  Setting `claude.pacing.horizon=5h` restores the even spread to the reset.
- `claude.pacing.five_hour_target` stays at 95 %.
  It bounds the forecast over the horizon only: sessions admitted early keep burning past it.
- The `window_room` pick factor divides by the horizon, capped at the reset,
  and the forecast it subtracts from the target shrinks with the horizon too.
  At 50 % used, four hours to the reset and 8 points an hour, one session scores (95 − 82) / 4 = 3.25 with a `5h` horizon
  and (95 − 58) / 1 = 37 with `1h`, more than elevenfold, while `weekly_spend` reads no horizon.
  This shifts the balance between the two factors at their unchanged weights.
  An account that admits still ranks above one that refuses.
- The seven-day window's forecast also reaches only the horizon.
  It is shown in the account views, orders nothing and refuses no session short of its limit.

## To check by hand

- Docs consistency: text claiming that a window spent early cannot reach its limit before its end was corrected
  in `docs/reference/claude-accounts.md`, in the `FiveHourTarget` comment in `pacing.go`
  and in the `five_hour_target` comment in `template.yaml`.
  Confirm that those places now agree with the one-hour horizon.
- After the merge, remove the interim overrides `claude.pacing.horizon=2h` and `claude.pacing.five_hour_target=100`
  from the machine layer that carries them, so that the shipped defaults apply there.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
