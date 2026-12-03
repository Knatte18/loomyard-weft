# README account rows: one line per window, short

`readme-account-two-lines` · Task · enhancement, board, claude · running · Friction-Reflect

## Seen (operator, 2026-12-03)

The board README's account rows put both windows of an account on one line, which is hard to read:

```
A [1]    5h absent · 7d 35% used, resets Dec 9 13:00 UTC, read 0m ago, forecast 52%
B [2]    5h 90% used, resets Dec 3 12:30 UTC, read 0m ago, forecast 94% · 7d 24% used, resets Dec 9 16:00 UTC, read 0m ago, forecast 43%
```

## Wanted

Each account gets two lines, one for its five-hour window and one for its seven-day window.
Each line is short and holds the use, how long ago it was read, the forecast,
and how long until the window resets together with the reset's date and time.
The forecast stays as it is; the operator finds it strong.

The README's renderer is in `internal/boardengine/beammodes.go`;
`internal/battencli/overviewaccounts.go` prints the same line for `lym beam status`.
The sampler session settles the exact wording with the operator, and whether `lym beam status` follows the same layout.
