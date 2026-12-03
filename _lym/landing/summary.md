# Account usage shows one short line per window

The README's account rows put both usage windows of an account on one line, which was hard to read.
Each window now has its own line, in the README and in the accounts block of a beam's window and `lym beam status`.

A window's line gives its use, the age of the reading, a stale mark where it applies, the forecast,
and the time left to its reset followed by the reset's date and time.
In the terminal block it reads:

```
accounts
  A, B [1]  5h  50% · read 2m ago · forecast 82% · resets in 4h 30m (Dec 2 16:30 UTC)
            7d  absent
  [3]       blocked until Dec 2 13:00 UTC
            5h  20% · read 6h ago · stale · forecast 20% · resets in 1h (Dec 2 13:00 UTC)
            7d  not reported
```

The README's table takes one row per such line and names the account in its first row only.

## Design decisions

- Both surfaces draw their lines from one exported formatter, `boardengine.AccountUsageLines`.
  `battencli` converts each `shuttleengine.AccountUsage` to a `boardengine.HubAccount`
  and adds only the aligned account name.
- An active usage limit's block takes a line of its own, ahead of the window lines.
- The use is a bare percentage, without the word "used".
- Reading ages and countdowns use the new `durfmt.FormatTwoUnits`: `12m`, `1h 5m` or `5d 23h`.
  It leaves out a zero second unit, and renders a negative span as `0m`,
  so a window whose reset time has passed reads `resets in 0m` before that past date.
- The forecast's wording is unchanged.

## To check by hand

- Look at the rendered README's account rows.
  The tests changed here pin the terminal block and the duration format, not the README's table.

## Merge danger

**Door:** two-way
**Blast radius:** `accounts`
