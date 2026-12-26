Fixed `TestTolerantRecords_NoStrictJSONDecode` (commit `eb7b55988`).
`answer-goal` in `internal/boardcli/goal.go` no longer calls `DisallowUnknownFields`.
It decodes with the package's `refuseUnknownKey`, so an unknown key in the payload or in one of its answers is still refused.

`lym gate test --gate darn-guards`, `lym gate test --gate darn-write` and `lym loom lint-comments` then passed.
Nothing was left unfixed.
