# P1 Python support in lym, with a Python glyph alphabet from quarry

Rendered 2026-12-06 11:40 UTC; every age below is as of then.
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
| T1 | **Go-kind literal exemptions still reached on a non-Go hub**<br>• four exempt go-kind sites run without their kind chosen | [`go-kind-literal-reach`](design-go-kind-literal-reach.md) | darn · solid | landing · Finalize | neve | `B [2]` | 14h<br>1h | parsers, gate, dotnet |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Python on the gate and in plans: red-first from the JUnit file, and quarry v0.5.0 glyphs in plan checks, citations and card scope** | [`python-gate-plans`](design-python-gate-plans.md) | darn · solid | T1 |  |  | 23h<br>0m | gate, quarry, parsers, docs |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | `draft` **Python on the farm: the uv-python toolchain, uv.lock wheel sends, and docs/python-hub.md** | [`python-farm`](design-python-farm.md) | darn · solid | T3 |  |  | 23h<br>0m | farm, gate, docs |
