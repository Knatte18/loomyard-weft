---
verdict: APPROVED
---

The diff makes the first option the board entry offers:
`parseSetFlags` rewrites a value of exactly `""` or `''` to the empty string,
so every `--set` write through `dispatch`, the only caller, takes it the same way as `key=`.
Template keys, open-map keys, per-name maps and profiles JSON entries all receive their pairs from that one parser.
No other `yamlengine.KV` builder reads a flag, so none bypasses it.
List and flow-mapping values such as `[""]` or `{a: ""}` are not equal to the bare quote pair and pass through unchanged.
In YAML a bare `""` is already the empty string, so no field can expect the two-character text from that spelling.

The two new rows of `TestDispatchSetProfiles` reproduce the board entry's profiles case.
Before the fix the write produced `lenses: '""'` and `lenses: "''"`, neither containing `lenses: ""`, so each row fails without the fix.
They are rows of the existing table, not new tests.

Commit `9eb758d18` carries a `Root-Cause:` trailer naming the parser's verbatim pass-through, the defect the diff removes.
The change description's claims match the diff, it names no tooling,
and its `two-way` door holds: no record format, setting meaning or outward push changes.
The doc comment, the package doc line and the help line describe the implemented behaviour and follow the surrounding conventions.

## Rejected

- code-affected-set LOW on `docs/overview.md:565-577`: the paragraph says nothing about empty values, so the diff leaves it accurate; adding a spelling there is optional, not a stale member of the affected set.
- Handler: the help line says `key=`, `key=""` and `key=''` each set the empty string, while a leaf with a null template tag stores null for an empty value. That serialization is the pre-existing `key=` behaviour the new spellings alias, and the line states the parsed value correctly.
