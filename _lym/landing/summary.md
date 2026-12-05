# config --set reads "" and '' as the empty string

`lym config <module> --set key=""` stored the two-character string `""` instead of an empty value.
A shell passes the quotes of a single-quoted `'key=""'` through as text, so `--resolved` then showed `lenses: '""'`.
Only the bare `key=` set the empty string.

`parseSetFlags` in `internal/configcli` now reads a value of two double quotes or two single quotes as the empty string, the same as `key=`.
The command's help text and the package doc state this.

## Design decisions

- The quotes are read as the empty string rather than refused, so the three spellings `key=`, `key=""` and `key=''` agree.
- Only a value that is exactly the quote pair is rewritten.
  A value that merely contains or starts with quotes, such as `"a"`, is stored as typed.
- The rewrite happens in `parseSetFlags`, ahead of `configengine.Set`, so it holds for every module's `--set`, not only profiles.

## Tests

`TestDispatchSetProfiles` gains two cases: a dotted profile key set to `""` and to `''` each write `lenses: ""`.
They were not run here.

## Merge danger

**Door:** two-way
**Blast radius:** configcli
