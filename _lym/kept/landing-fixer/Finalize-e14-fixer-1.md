verdict: fixed

## Parent changes

## Fixes

- `8668db6e6` fixes `TestOverview_RealFilePassesCheck`: the `PATTERN-lym-files` entry's rule text was 335 characters, over the 280 cap. It is now 276, and the background's opening line in `pattern/PATTERN-lym-files.md` carries the same wording. `lym gate test --tier 2 ./internal/pattern` passes, 71 of 71.
