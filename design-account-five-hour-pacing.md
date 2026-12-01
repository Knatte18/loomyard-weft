# Pace an account's five-hour window so parallel runs do not spend it in its first hour

`account-five-hour-pacing` · Note · enhancement, claude, dobby

Depends on: [`project-chain-settings`](design-project-chain-settings.md)

## Seen (2026-12-01)

Account 2 reached 50% of its five-hour window about one hour into the window, with five to six runs in flight.
At that rate it hits its 75% threshold well before the window resets, and every run then waits out the rest of the window.
Account 1 sat at 81% of its seven-day window, near its 85% threshold, so it could not take the load.

## Idea

Pace the use of an account with a five-hour window over that window, so parallel runs do not spend it in its first hour.
Dobby compares the account's used share with the share of the window gone:
when use runs ahead of time by more than a set margin, it holds new run starts on that account, and runs already in flight go on.
It starts runs again once time catches up with use, or the window resets.
The margin, and whether pacing is on, are config keys under the accounts' usage thresholds.
