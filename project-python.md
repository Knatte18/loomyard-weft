# P1 Python support in lym, with a Python glyph alphabet from quarry

Rendered 2026-12-05 14:04 UTC; every age below is as of then.
Under: [Board](README.md).

[`python`](design-python.md) · Age 3h · Owner `neve`

## Operator decision (2026-12-05): stopped until languages are config

No more Python work until a design lands under which adding a language is about one config entry plus quarry's glyph alphabet for it.
The remaining members are back to draft and are not released until that design exists; they are rewritten against it, or replaced by it.
`python-scoper` and `python-support` had already landed.

## Aim (operator, 2026-12-05)

lym supports Python repositories as it supports Go and C#/.NET: a Python hub gets gated runs, plans whose cards cite Python code by glyph, and farm runs.

## Parts

- **Quarry's Python glyph alphabet**: built in the quarry repository by the quarry hub's orch (`qry:orch`), beside its Go and C# alphabets (quarry `7fb89f3`, "Add a C# glyph alphabet beside Go, chosen by extension").
  It ships as a quarry release; lym depends on quarry through `go.mod` (`github.com/Knatte18/quarry`).
- **lym's side**: python-support holds it: a `python` scoper, the red-first gate, plan glyphs and card seeds for Python files, the hub setup docs and a `python` farm toolchain.
  Its plan-glyph part takes the quarry release with the Python alphabet.

## Coordination with quarry

The two orchs coordinate through creel, `ly:orch` with `qry:orch`.
quarry owns the glyph grammar for Python; lym takes it as quarry exposes it and asks quarry for any change to it, never working around it in lym.
Each side tells the other when a release or a change of the alphabet's shape lands.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Adding a language is one config entry plus quarry's glyph alphabet** | [`language-as-config`](design-language-as-config.md)<br>[Sketch](decision-language-as-config.md) | raddle | Raddle-File | neve | `B [2]` | 48m<br>9m | gate, farm, parsers, loom, quarry, config |
| T15 | **The pytest counter reads JUnit XML results, on this machine and returned from the farm** | [`pytest-counter`](design-pytest-counter.md)<br>[Sketch](decision-pytest-counter.md) | jacquard · lean | Weave · Weaver | neve | `B [2]` | 1h<br>1h | gate, farm |

## Draft (6)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | `draft` **Adding a language is one row of lym's shipped language table** | [`language-table`](design-language-table.md)<br>[Sketch](decision-language-table.md) | jacquard · solid | T2 |  |  | 0m<br>0m | gate, farm, parsers, loom, config, process, landing, webster, dotnet, docs, pattern, heddle, stencil |
| T17 | `draft` **Red-first for the python scoper: the base's code under the head's tests, judged from the JUnit file** | [`python-red-first`](design-python-red-first.md)<br>[Sketch](decision-python-red-first.md) | jacquard · lean | T15 |  |  | 1h<br>1h | gate |
| T18 | `draft` **The python farm toolchain, and a local run for any worktree toolchain the farm does not hold** | [`python-farm-toolchain`](design-python-farm-toolchain.md)<br>[Sketch](decision-python-farm-toolchain.md) | jacquard · lean | T17 |  |  | 1h<br>1h | farm, gate |
| T19 | `draft` **A python hub's farm runs: uv.lock dependencies, wheel sends and the python farm language** | [`python-farm-deps`](design-python-farm-deps.md)<br>[Sketch](decision-python-farm-deps.md) | jacquard · lean | T18 |  |  | 1h<br>1h | farm, gate, docs |
| T20 | `draft` **docs/python-hub.md and the python lines of docs/gate-farm.md** | [`python-hub-docs`](design-python-hub-docs.md)<br>[Sketch](decision-python-hub-docs.md) | darn · docs | T19 |  |  | 1h<br>1h | docs |
| T21 | `draft` **Python plans: quarry v0.5.0's Python glyphs in plan checks, citations and card scope** | [`python-plan-glyphs`](design-python-plan-glyphs.md)<br>[Sketch](decision-python-plan-glyphs.md) | jacquard · lean | T19<br>E2 |  |  | 1h<br>1h | quarry, parsers, loom, webster, gate |
