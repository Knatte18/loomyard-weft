verdict: fixed

## Parent changes

## Fixes

- `adcc22754` fixes `TestOverview_RealFilePassesCheck` in `internal/pattern`: the `PATTERN-closed-area` entry's rule text was 361 characters, over the 280 cap. The grant source ("from lym geometry and the area file") and the precise daemon clause ("no daemon that needs more than its pair and the Bolt checkout") move to a new background file, `pattern/PATTERN-closed-area.md`, which the entry now links; the entry keeps "starts no hub-wide daemon". `lym gate test --tier 2 ./internal/pattern` passes, 70 passed, 0 skipped; tier 0 passes too.
