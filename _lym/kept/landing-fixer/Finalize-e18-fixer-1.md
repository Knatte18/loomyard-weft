verdict: fixed

## Parent changes

## Fixes

- `d12d84044` fixed `TestOverview_RealFilePassesCheck` in `internal/pattern`: the `PATTERN-pair-remote` entry in `PATTERN.md` had a 387-character rule text, which is over the 280 cap. It is reworded to 280 characters and keeps every rule, including the pusher's Bolt-hold yield and its branch rescue. The `internal/pattern` tier2 run passes (70 of 70).
