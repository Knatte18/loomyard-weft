verdict: fixed

## Parent changes

## Fixes

- `747fe5ea6` — fixed `TestOverview_RealFilePassesCheck` in `internal/pattern`: the `PATTERN-closed-area` rule text was 286 characters, over the 280 cap; "a process inside a tent" became "tented process" in `PATTERN.md` and in the matching `Rule:` line of `pattern/PATTERN-closed-area.md`, and the rule means the same; `lym gate test --tier 2 ./internal/pattern` passes (71 of 71).
