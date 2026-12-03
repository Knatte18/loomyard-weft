# Admission guards only the five-hour window; key rates count real shares

With `beam.account: auto`, an account could be refused for a whole day at a low weekly use.
Admission held every usage window to one `claude.pacing.target`, 85 % by default,
and forecast each window five hours ahead at the present burn.
So the seven-day window refused a session whenever five hours of burn would pass 85 %,
though the hub does not run around the clock and a busy day may spend the week's quota.
The burn itself was also inflated, which made that refusal come far sooner than the real use warranted.

## What changes

**The burn measurement no longer overcounts.**
A pair of samples shares its rise equally among the sessions active at the later sample,
so the tally of one kind, or one kind and model, usually holds a fraction of a point.
Every tally was floored at one point before it became a rate,
so a key with a 0.05-point share over twenty minutes rated at 3 points an hour.
A dozen such keys active together summed to a burn of 36 points an hour, though their shares came to 1.8 points an hour.
Now a kind's or a kind and model's key rates at its own share over its active time.
A key whose sessions saw no rise gives no rate of its own, and the next key, ending at the whole account, decides.
Only the whole account's rate keeps the one-point bound:
there it means what it says, that the window never ticked while the account's sessions ran.
The regression rows in `TestMeasureRates` pin both cases.
One session's half of a one-point rise over an hour now rates at 0.5 points an hour, where the floor gave 1.
A key that saw no rise for half an hour now takes the account's 1 point an hour, where the floor gave 2.

**Admission checks the five-hour window only.**
The seven-day window refuses no session; it still weighs in the pick's order through `weekly_spend`,
and every view still shows its forecast.
The five-hour window is held to a new machine key, `claude.pacing.five_hour_target`, 95 by default,
so admission keeps an account as close to its five-hour limit as it can without reaching it.
A forecast at the target admits, and one past it refuses.
The pick's factors, `weekly_spend` and `window_room`, pace to the same target.

`claude.pacing.target` is retired.
A machine file that still sets it loads, and the key reads as absent.

## Design decisions

- **A new key, not a renamed one.** The old target held every window, and its default sat far from the limit.
  Every `claude.pacing` key is a machine key, and nothing rewrites the machine layer,
  so a move table could not carry a value there anyway.
  Retiring the old key keeps a machine file that sets it loadable.
- **95 as the default.** It leaves room for the forecast's error at the five-hour limit while running close to it.
  The setting takes any value above 0 and at most 100.
- **An account whose plan reports no five-hour window** is refused only by a usage limit or, while no rate is measured, by the fallback cap.
  The rule that a window the account never reported never binds is unchanged.

## Tests

- `TestMeasureRates` gains the two regression rows above.
- `TestAccountForecast_Refusal` gains a seven-day forecast of 110 % that admits, a five-hour forecast at the target that admits,
  and moves the no-rate refusal to 96 %.
- The pick, reservation and account-view tests that relied on a 95 % or 90 % five-hour use, or a full seven-day window, to refuse
  now use a use past the new target in the five-hour window, and the one total that the target feeds moves from 90 to 110.

## Docs

`docs/reference/claude-accounts.md`, `docs/overview.md`, the package doc and the template's comments describe the new rule and setting.

## Merge danger

**Door:** two-way
**Blast radius:** claude
