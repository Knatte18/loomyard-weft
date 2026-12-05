verdict: fixed

## Parent changes

## Fixes

- 71b64e5c9 — `TestOverview_RealFilePassesCheck` failed because the `PATTERN-gate-farm` entry in `PATTERN.md` had 387 characters of rule text, over the 280 cap. The entry is now 279 characters and still says the farm never runs as root. The background file `pattern/PATTERN-gate-farm.md` keeps the full wording, including the root steps in the setup script. `lym gate test --tier 2 ./internal/pattern` passes: 70 passed, 0 failed.
