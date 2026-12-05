# Adding a language is one row of lym's shipped language table

`language-table` · Task · enhancement, gate, farm, parsers, loom, config, process, landing, webster, dotnet, docs, pattern, heddle, stencil · draft

Decision record: [Sketch](decision-language-table.md)

Depends on: [`gate-target-list-read-cost`](design-gate-target-list-read-cost.md), [`pytest-counter`](design-pytest-counter.md)

Filed from the Sketch `language-as-config`.

Takes: The Sketch's decision record whole, every step of D1 to D10. The record's added entry of 2026-12-05 is later than D9 and holds: pytest-counter runs on, its counter joining the tier-level set of D4; pytest-counter and this task both change internal/gateslot, internal/gatecli (farmBar among them), internal/farmwire and internal/farmserve, so the run that lands second merges onto the other's lines in those packages; the plan is written against the tree as it stands when written and leaves pytest-counter's counter, results and JUnit wire lines as they are. The parent is asked to fold that entry into D9 and Open risks; until then this text carries it.
Delivers: One shipped language table in internal/langtable with the rows go, none, dotnet and python; every gate, farm, plan, landing, shell guard and lym loom fmt site of Scope reading the hub's row, the plan's row, the extension's row or every row, with results unchanged bar plans naming dotnet or python being accepted; one kind registry per concern in its owning package; the tier0 literal scan; docs/languages.md, the overview module line, the glossary line, the plan spec and stencil text; PATTERN-language-table and the widened PATTERN-leaf-packages; the scoper table of internal/gateslot/scoper.go removed.
Exports: internal/langtable's table and row types, its one load of the embedded file and its parser of a file a test hands it; the declared kind names per concern; the registries keyed by kind in gatecli (scope, red-first, gate extras), buildcache, farmlisten and farmserve (toolchain), farmwire, farmlisten and farmserve (dependency), planparser and planglyph (plan kind) and loomcli (formatter kind); the python row that the rewritten python drafts extend.

The part changes these packages:

- internal/langtable (about 650 changed lines)
- internal/gateslot (about 300 changed lines)
- internal/gatecli (about 450 changed lines)
- internal/buildcache (about 30 changed lines)
- internal/beamcli (about 10 changed lines)
- internal/farmwire (about 230 changed lines)
- internal/farmlisten (about 300 changed lines)
- internal/farmserve (about 450 changed lines)
- internal/planparser (about 320 changed lines)
- internal/planglyph (about 110 changed lines)
- internal/loomshed (about 60 changed lines)
- internal/batcher (about 10 changed lines)
- internal/runplan (about 10 changed lines)
- internal/loomcli (about 130 changed lines)
- internal/landingshed (about 60 changed lines)
- internal/shellguard (about 70 changed lines)
- internal/heddleengine (about 2 changed lines)
- docs (about 150 changed lines)
- contracts (about 30 changed lines)
- pattern (about 40 changed lines)
