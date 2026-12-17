---
round: 2
focus:
  - "In internal/driftengine/reinterpret.go, `skipFileArgument` and `DropSkipFileArguments`: which command texts have an argument removed, and does any removal also take a token that is not the skip-file argument, or leave an unsafe use unflagged? Settle it for a valueless long switch before a positional `{skip_file}`, such as `cat --number {skip_file} {baseline_dir}`, and for the repeat loop on `run --rm -e A={skip_file} {skip_file} {baseline_dir}`. Check that the comments, internal/driftengine/doc.go and _lym/landing/summary.md state the same rule as the code."
  - "In the flagged line built by `DropSkipFileArguments` (internal/driftengine/reinterpret.go): does following its `lym config drift --set` advice as written keep the step's other keys, such as `dir`, `env` and `timeout_min`?"
  - "In the step loop of `DropSkipFileArguments`: what happens to a command holding both a removable and an unremovable `{skip_file}` use, such as `run --skip-file {skip_file} {baseline_dir} {skip_file}`, measured against the goal that a command which cannot be repaired safely is flagged and left as it is? Check that the flagged and rewrote lines and the tests agree with that behaviour."
  - "Do the claims about which runs refuse a command holding `{skip_file}` (the flagged line, the doc comment of `DropSkipFileArguments`, _lym/landing/summary.md) match `CheckRetiredPlaceholders` in internal/driftengine/config.go for a disabled drift config and for `drift.compare` when `drift.diff` is not `command`?"
  - "Does the account of the cause in _lym/landing/summary.md and in the commits' Root-Cause trailers match what the drift migration deleted in commit 3d3b48127 actually removed and flagged (internal/driftengine/diffmode.go at 3d3b48127^)?"
---
