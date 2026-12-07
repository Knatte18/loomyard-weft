# P1 Python support in lym, with a Python glyph alphabet from quarry

Rendered 2026-12-07 11:29 UTC; every age below is as of then.
Under: [Board](README.md).

[`python`](design-python.md) · Age 2d · Owner `neve`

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
| T1 | **Implementer prompt tells the agent to rename Python symbols with rope, but nothing provides rope or says how to run it** | [`python-rename-tool-runnable`](design-python-rename-tool-runnable.md) | darn · light | landing · Finalize | neve | `B [2]` | 1h<br>1h | webster, stencil, profiles |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Trial a Python hub gate run on the septim farm**<br>• **Parked**: Operator hold (2026-12-07): waits until the septim farm is on<br>• One darn run on pyt with its gate calls on the real septim farm | [`pyt-septim-farm-trial`](design-pyt-septim-farm-trial.md) | darn · research | T4 |  |  | 1h<br>56m | farm, gate |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Set the Python hub's rename tool rule and rename check** | [`python-rename-to-followup-f1b2d0`](design-python-rename-to-followup-f1b2d0.md) |  | 18m<br>18m | config, profiles |
