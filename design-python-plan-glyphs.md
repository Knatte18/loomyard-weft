# Python plans: quarry v0.5.0's Python glyphs in plan checks, citations and card scope

`python-plan-glyphs` · Task · feature, quarry, parsers, loom, webster, gate · draft

Decision record: [Sketch](decision-python-plan-glyphs.md)

Depends on: [`python-hub-docs`](design-python-hub-docs.md), [`language-table-plan`](design-language-table-plan.md), [`arras-remove`](design-arras-remove.md)

Filed from the Sketch `python-support`; rewritten against the language table (`language-as-config` D9, 2026-12-05).

Takes: D9 whole, on the plan checks `language-table-plan` moves onto the language table:
go.mod takes quarry v0.5.0, which ships the Python alphabet;
the python row's plan group in `internal/langtable/languages.yaml` gains its glyph alphabet name as quarry spells it, its test-file patterns and a plan kind `python` (new);
the `python` plan kind, declared in `internal/langtable` and registered in the plan kind registry, gives a Python plan its card seeds;
the python row's `card_as_diff` turns false, and the `python-test-files` scope kind derives scope card from those seeds with pythonimpact's closure.
The table-driven plan checks themselves are language-table-plan's, not this task's.

Delivers: A python plan's cards cite Python code by quarry's glyphs, pass the plan gate, and scope their gate runs by card.

Exports: the python row's plan group, the `python` plan kind and its registry entry, the `python-test-files` scope kind's card derivation.

The part changes these packages:

- go.mod (about 5 changed lines)
- internal/langtable (about 20 changed lines)
- the plan kind registry's package, internal/planparser or internal/planglyph as language-table-plan leaves it (about 150 changed lines)
- internal/gatecli (about 150 changed lines)
- docs (about 5 changed lines)
