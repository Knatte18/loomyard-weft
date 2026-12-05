# Python support in lym, with a Python glyph alphabet from quarry

`python` · Project · feature, gate, loom, farm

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
