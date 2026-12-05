# Red-first for the python scoper: the base's code under the head's tests, judged from the JUnit file

`python-red-first` · Task · feature, gate · draft

Decision record: [Sketch](decision-python-red-first.md)

Depends on: [`language-table-plan`](design-language-table-plan.md), [`language-literal-sweep`](design-language-literal-sweep.md), [`csharp-seeds-by-plan-kind`](design-csharp-seeds-by-plan-kind.md)

Filed from the Sketch `python-support`; rewritten against the language table (`language-as-config` D9, 2026-12-05).

Takes: D4 whole: a red-first kind `python-checkout` (new) declared in `internal/langtable`, registered in gatecli's `redFirstKinds` and named in the python row of `internal/langtable/languages.yaml`, with `docs/languages.md`'s kinds table;
test-side directories and the kept files, the worktree's `.venv` linked into the checkout through fslink, no shared build in red-first,
pythonimpact's changed-test names and node ids, a JUnit file per invocation kept after counting, and the python judge's verdicts read from that file at any exit code.
D5's steps for a gate run: lym finds and runs no interpreter, and red-first reaches the `.venv` through its link; the documented setup is python-hub-docs' part of D5.

Delivers: lym gate red-first judges a bug run on a python hub red or green from the base's code under the head's changed tests.

Exports: `pythonimpact.ChangedTests`, `langtable.RedFirstPythonCheckout` and its `redFirstKinds` entry in gatecli (`redfirstpython.go` beside `redfirstdotnet.go`).

The part changes these packages:

- internal/pythonimpact (about 450 changed lines)
- internal/gatecli (about 650 changed lines)
- internal/langtable (about 15 changed lines)
- docs (about 5 changed lines)
