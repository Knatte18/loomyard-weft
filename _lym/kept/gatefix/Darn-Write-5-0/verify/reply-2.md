Fixed: `TestTolerantRecords_NoStrictJSONDecode`.
`internal/boardcli/triagestart.go` no longer calls `DisallowUnknownFields`.
It still refuses an unknown key inside a note, now through the payload-key check.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both pass after the fix,
and `lym loom lint-comments` reports no finding.

Left: nothing.
