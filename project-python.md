# P1 Python support in lym, with a Python glyph alphabet from quarry

Rendered 2026-12-05 12:15 UTC; every age below is as of then.
Under: [Board](README.md).

[`python`](design-python.md) · Age 1h · Owner `neve`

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
| T4 | **Python support: a python scoper and the gate, plan and farm parts that hang on it** | [`python-support`](design-python-support.md)<br>[Sketch](decision-python-support.md) | raddle | starting · Worktree-Create | neve |  | 1h<br>0m | gate, loom, farm |
