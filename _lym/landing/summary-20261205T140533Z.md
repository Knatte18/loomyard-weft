# config --set reads a value of "" or '' as the empty string

A single-quoted `--set 'key=""'` reaches the command with the two quote characters as its value,
and the write stored them as text: `--resolved` then showed `lenses: '""'` instead of an empty value.
`parseSetFlags` in `internal/configcli` now reads a value of exactly `""` or `''` as the empty string, the same as `key=`.
Any other value, a quoted non-empty one included, is passed through as before.

## Design decisions

- The value is read as the empty string rather than refused, since the empty string is what a user writing `key=""` means.
- The conversion sits at the flag parser, the one boundary every `--set` path passes through,
  so the template, open-map, per-name and JSON-entry writers all take the empty value without a change of their own.
- The `lym config` help and the `configcli` package doc name the three spellings of the empty value.

## Tests

`TestDispatchSetProfiles` gains two rows that set a profile's `jacquard.plan.lenses` to `""` and to `''`
and expect the hub file to hold `lenses: ""`.

## Merge danger

**Door:** two-way
**Blast radius:** config
