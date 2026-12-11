verdict: fixed

## Parent changes

## Fixes

- `2e17d0931` — fixed `TestOverview_RealFilePassesCheck` in `internal/pattern`: the rule text of the `PATTERN-gitrepo-client-boundary` entry in `PATTERN.md` was 319 characters, over the 280 cap; the hooks-and-overrides clause now reads "git runs only lym's hooks, with program-running keys overridden", bringing the text to 274 characters. The background file keeps the full wording. `lym gate test --tier 2 ./internal/pattern` passes 71 of 71.
