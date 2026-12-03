verdict: fixed

## Parent changes

## Fixes

- b1faf62e3 — `TestOverview_RealFilePassesCheck` failed because the `PATTERN-gate-farm` entry in `PATTERN.md` was 282 characters, over the 280 cap, after "modules" became "dependencies"; "stays in RAM and loopback-only" now reads "stays in RAM, loopback-only", and the test passes in tier 2.
