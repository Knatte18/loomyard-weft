# Account pick: lacking five-hour window is full room; weigh weekly spend

The auto account pick kept sending every session to the account with less weekly room left.
One account reported no five-hour window, with 79% of its week used;
the other had its five-hour window at 1% and 87% of its week used.
Every pick went to the second account, so the gap between their weekly use kept growing.

## What changes

- `windowRoomScore` (`internal/shuttleengine/claudeengine/pickorder.go`) no longer scores a five-hour window the account's plan lacks as 0.
  Such a window never binds, so it now scores as an unused window:
  its forecast is 0% used with no burn, and it goes through the same formula as any other window.
- Both pick factors now score against an even reference, so the default weights of 1 give each a like share of the total:
  - `window_room` is the room under the five-hour target as a share of that target,
    over the window's horizon as a share of `claude.pacing.horizon`.
    An unused window whose reset lies past the pacing horizon scores 1;
    a window near its reset still scores higher, so room that its reset would lose is spent first.
  - `weekly_spend` is the reachable weekly headroom per hour to the weekly reset,
    as a multiple of the whole quota spread evenly over the week.
    An account that must burn at that even pace to spend its headroom scores 1.

  Before, `window_room` scored in the tens (points an hour over a one-hour horizon)
  while `weekly_spend` scored near 0.5, so the weekly factor never changed the order.
- The default weights stay at 1.
  The template's comments, the package doc, `docs/reference/claude-accounts.md` and the account pick part of `docs/overview.md`
  describe the new scales.

## Design decisions

- The report of this bug held that a five-hour window that expired loses its reading and so reads as one the plan lacks.
  That does not happen: the stored usage record never drops a window (`mergeUsage` keeps every window one side holds),
  and a stored reading whose reset has passed already reads as a fresh window with its full room and length.
  The account in question had reported no five-hour window at all:
  neither its usage record nor its day of samples holds one, though its weekly use rose from 73% to 79% over that day.
  Its window is one its plan does not report, so the account overview's `absent` for it is correct and stays.
  The fix therefore lies in how a lacking window scores, not in when a window counts as lacking.
- A plan lacking the seven-day window still scores 0 on `weekly_spend`; that case was not part of this report and is left as it was.
- `TestClaude_AccountOverview`'s next pick changes from account 1 to account 2.
  Account 2 there has 80% of its week left and an hour to its weekly reset, so the pick now spends that headroom before it is lost,
  where before account 1's nearly unused five-hour window outscored it.

## Tests

`TestOrderCandidates` gains two rows, each failing on the old scoring:

- `AnAccountWhosePlanReportsNoFiveHourWindowWithLessWeeklyUseRanksFirst`:
  the case above, with account 1 reporting only its week at 79% and account 2 at 1% and 87%; account 1 now ranks first.
- `MoreWeeklyHeadroomPerHourOutweighsALittleLessFiveHourRoom`:
  account 1 at 20% of its five-hour window and 79% of its week ranks ahead of account 2 at 1% and 87%.

`TestClaude_AccountOverview`'s expected next pick and reason follow the new scales.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
