# Gate fix reply

## Fixed

Every wrapped-break and line-length finding in the report, all in comments under `internal/gatecli`, is fixed in commit `e92a83249`.
Only comments changed.

`lym loom lint-comments --base 17b00ba3a` reports no findings, and `lym gate test --gate darn-write` exited 0.

## Left

Nothing.
