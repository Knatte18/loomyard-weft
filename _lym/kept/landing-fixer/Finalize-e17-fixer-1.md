verdict: fixed

## Parent changes

## Fixes

- `dca968a8f` fixes `TestOverview_RealFilePassesCheck` in `internal/pattern`: the `PATTERN-pair-remote` entry's rule text grew to 356 characters, over the 280 cap, when the branch added the milestone or max-age timing and the machine-wide wait on host network failures. The entry now fits in 278 characters and still states both additions. The clause on rescuing refused branches left the one-line summary; the "Push both sides" section of `pattern/PATTERN-pair-remote.md` still holds that rule. The `internal/pattern` tier 2 tests pass: 70 of 70.
