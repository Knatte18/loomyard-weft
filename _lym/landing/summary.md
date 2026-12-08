# Account pick: a missing 5h window is full room, weekly spend counts

The auto account pick kept choosing the account that had spent more of its week, so the gap between accounts grew.
It had two causes:

- An account with no five-hour reading, but with readings of other windows, scored 0 for five-hour room.
- At typical readings `weekly_spend` scored far smaller than `window_room`,
  so at equal weights the five-hour room decided the order.

With this change such an account scores as having an unused five-hour window,
and the two factors are on comparable scales, so the default weights give weekly spend a real share of the pick.

## Design decisions

- `weekly_spend` is now a multiple of the even pace: the whole quota spread over the week.
- `window_room` is now the room under the five-hour target as a share of that target,
  over the window's horizon as a share of `claude.pacing.horizon`, taken as at most five hours.
  An unused window with no measured session rate, whose reset lies past that horizon, scores 1.
- A window nearer its reset than that horizon can score above 1, which favors spending room the reset would lose.
- The default weights stay 1 and 1.
- A set `claude.pacing.weights` now gives a different balance, and no automatic rewrite is possible.
  The claude config module gains a flag-only reinterpretation, `claude-pacing-weights-rescaled`.
  It flags a hub base `claude.yaml` that sets the weights, changes nothing in it,
  and names `lym config claude --layer default --unset pacing.weights`.
  Engine config modules in `internal/shuttleengines` can now declare reinterpretations, which `configreg` copies over.
- The scores in the pick's reason text and ledger records are on the new scales.

## To check

- `lym beam status` does not yet show a five-hour window with no reading as unused:
  on an account that has other readings it still prints `absent`.
  `forecastAccount` also still cannot tell a window the plan never had from one the record no longer holds.
  Only the score changed.
- The meaning of a set `claude.pacing.weights` changes.
  Check that the flag in `internal/shuttleengine/claudeengine/reinterpret.go` is enough warning:
  it reads only the hub base `claude.yaml`, so weights set in another config layer, such as the machine file, are not flagged.

## Merge danger

**Door:** one-way
**Blast radius:** claudeengine
