# P1 Python support in lym, with a Python glyph alphabet from quarry

Rendered 2026-12-07 07:58 UTC; every age below is as of then.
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
| T1 | **Glyph chain test for Python plans in planglyph**<br>• One broad TestGlyphChain_Python like the CSharp one | [`python-glyph-chain-test`](design-python-glyph-chain-test.md) | darn · light | landing · Finalize | neve | `B [2]` | 13h<br>16m | quarry, parsers |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Per-language behaviour in planglyph, no C#-else-Go branches**<br>• Replace planglyph C#-else-Go branches with per-language behaviour; fixes the three Python method faults | [`py-planglyph-methods`](design-py-planglyph-methods.md) | darn · solid | T1 |  |  | 10m<br>0m | parsers, quarry |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **RefScope reads a dotted Python module self glyph as a path**<br>• shapes.circle# scopes a file named shapes.circle, and a one-segment module scopes a directory | [`py-module-scope-as-path`](design-py-module-scope-as-path.md) | darn · light | T1<br>T2 |  |  | 10m<br>3m | parsers |

## Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R4 |  | **Tapestry trial on pyt to run the Python glyph chain on real code**<br>• One tapestry task on pyt that creates, re-signs and renames Python methods | [`pyt-tapestry-trial`](design-pyt-tapestry-trial.md) | T4 |  | 0m<br>0m | parsers, quarry |
