# P1 Python support in lym, with a Python glyph alphabet from quarry

Rendered 2026-12-05 14:35 UTC; every age below is as of then.
Under: [Board](README.md).

[`python`](design-python.md) · Age 4h · Owner `neve`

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

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **The pytest counter reads JUnit XML results, on this machine and returned from the farm** | [`pytest-counter`](design-pytest-counter.md)<br>[Sketch](decision-pytest-counter.md) | jacquard · lean | halted · Weave · Weaver | neve | `B [2]` | 2h<br>2h | gate, farm |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Language table, part 1: the table, and the gate, build cache, shell guard and landing reading it** | [`language-table-gate`](design-language-table-gate.md) | darn · solid | T2<br>T15<br>T24<br>T23 |  |  | 30m<br>5m | gate, config, landing, process, pattern, heddle, docs |

## Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **Language table, part 2: the farm's toolchain and dependency seams read the rows** | [`language-table-farm`](design-language-table-farm.md) | darn · solid | T5 |  |  | 5m<br>5m | farm, docs |

## Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **Language table, part 3: plan checks, citations and loom fmt read the rows, and a literal scan** | [`language-table-plan`](design-language-table-plan.md) | darn · solid | T26 |  |  | 5m<br>5m | parsers, loom, webster, stencil, docs, quarry |

## Draft (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | `draft` **Red-first for the python scoper: the base's code under the head's tests, judged from the JUnit file** | [`python-red-first`](design-python-red-first.md)<br>[Sketch](decision-python-red-first.md) | jacquard · lean | T15 |  |  | 2h<br>2h | gate |
| T18 | `draft` **The python farm toolchain, and a local run for any worktree toolchain the farm does not hold** | [`python-farm-toolchain`](design-python-farm-toolchain.md)<br>[Sketch](decision-python-farm-toolchain.md) | jacquard · lean | T17 |  |  | 2h<br>2h | farm, gate |
| T19 | `draft` **A python hub's farm runs: uv.lock dependencies, wheel sends and the python farm language** | [`python-farm-deps`](design-python-farm-deps.md)<br>[Sketch](decision-python-farm-deps.md) | jacquard · lean | T18 |  |  | 2h<br>2h | farm, gate, docs |
| T20 | `draft` **docs/python-hub.md and the python lines of docs/gate-farm.md** | [`python-hub-docs`](design-python-hub-docs.md)<br>[Sketch](decision-python-hub-docs.md) | darn · docs | T19 |  |  | 2h<br>2h | docs |
| T21 | `draft` **Python plans: quarry v0.5.0's Python glyphs in plan checks, citations and card scope** | [`python-plan-glyphs`](design-python-plan-glyphs.md)<br>[Sketch](decision-python-plan-glyphs.md) | jacquard · lean | T19<br>E2 |  |  | 2h<br>2h | quarry, parsers, loom, webster, gate |
