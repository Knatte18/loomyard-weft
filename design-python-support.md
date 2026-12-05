# Python support: a python scoper and the gate, plan and farm parts that hang on it

`python-support` · Task · sketch, gate, loom, farm · starting · Worktree-Create

Decision record: [Sketch](decision-python-support.md)

## Seen (operator, 2026-12-05)

The operator wants lym to support Python repositories.
Today lym's language-specific parts know Go and C#/.NET only:

- `gate.scoper` is `go` (`internal/impactset`) or `dotnet` (`internal/dotnetimpact`); it picks the packages a `lym gate test` run covers.
- The red-first gate (`internal/loomshed/redfirstgate.go`) passes a hub whose scoper is neither, since it cannot show a test red there.
- Plan glyphs and card seeds (`internal/planglyph`, `internal/planparser/csharpseed.go`) know Go and C#.
- `language.yaml` names a hub's skills and rename tools; scribe already ships `scribe:python-comments`, `scribe:python-testing` and `scribe:python-build`.
- The farm's toolchains (`farm.toolchains`) cover Go and dotnet.
- Every lym session refuses python unless the hub sets `shuttle.deny_python: false`.

## Idea

A `python` scoper and the parts that hang on it, so a Python hub gets the same gated runs a Go hub gets:

- a `python` scoper that maps a diff to the test modules to run, falling back to the whole suite as the Go scoper does;
- the red-first gate working for it, with pytest as the runner;
- plan glyphs and card seeds for Python files;
- a documented `language.yaml` and `gate.yaml` setup for a Python hub, with its rename tool (such as rope) and `shuttle.deny_python: false`;
- a `python` farm toolchain.

Open for a Discussion: how a run finds the interpreter and virtual environment, which test runners besides pytest, and how far the scoper reads imports.
