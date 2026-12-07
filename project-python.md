# P1 Python support in lym, with a Python glyph alphabet from quarry

Rendered 2026-12-07 07:49 UTC; every age below is as of then.
Under: [Board](README.md).

[`python`](design-python.md) · Age 1d · Owner `neve`

## Aim (operator, 2026-12-05)

lym supports Python repositories as it supports Go and C#/.NET: a Python hub gets gated runs, plans whose cards cite Python code by glyph, and farm runs.

## Languages as config (operator, 2026-12-05)

Adding a language is about one config entry plus quarry's glyph alphabet for it.
The approved `language-as-config` design is built by `language-table-gate`, `language-table-farm` and `language-table-plan`, in that order.
The python tasks were rewritten against its record's D9 once `language-table-gate` landed, and they run after the table's last part.
`python-scoper`, `python-support` and `pytest-counter` have landed.

## Parts

- **Quarry's Python glyph alphabet**: built in the quarry repository by the quarry hub's orch (`qry:orch`), beside its Go and C# alphabets (quarry `7fb89f3`, "Add a C# glyph alphabet beside Go, chosen by extension").
  It ships as a quarry release; lym depends on quarry through `go.mod` (`github.com/Knatte18/quarry`).
- **lym's side**: the language table's python row, the red-first kind, the farm block and toolchain kind, the dependency kind, the hub docs, and the python row's glyph name, test-file patterns and plan kind with the quarry bump.

## Coordination with quarry

The two orchs coordinate through creel, `ly:orch` with `qry:orch`.
quarry owns the glyph grammar for Python; lym takes it as quarry exposes it and asks quarry for any change to it, never working around it in lym.
Each side tells the other when a release or a change of the alphabet's shape lands.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Glyph chain test for Python plans in planglyph**<br>• One broad TestGlyphChain_Python like the CSharp one | [`python-glyph-chain-test`](design-python-glyph-chain-test.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 13h<br>6m | quarry, parsers |

## Bugs (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **Python method Create and re-sign heads lose their class**<br>• A Python Create or re-sign head reaches quarry.Name with no Owner, so a method names as a module function | [`py-glyph-method-owner`](design-py-glyph-method-owner.md) |  | 0m<br>0m |  |
| B3 |  | **isInterfaceMethod reads every Python method as a Go interface method**<br>• A Python method rename is handle-name-failed and a re-sign is resign-interface-method | [`py-glyph-interface-method`](design-py-glyph-interface-method.md) |  | 0m<br>0m |  |
| B4 |  | **A handle body the Python alphabet rejects is named as Go**<br>• createDeclarationLanguage falls back to Go for a rejected Python body and adds create-new-unit | [`py-handle-named-as-go`](design-py-handle-named-as-go.md) |  | 0m<br>0m |  |
| B5 |  | **RefScope reads a dotted Python module self glyph as a path**<br>• shapes.circle# scopes a file named shapes.circle, and a one-segment module scopes a directory | [`py-module-scope-as-path`](design-py-module-scope-as-path.md) |  | 0m<br>0m |  |
