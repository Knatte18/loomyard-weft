# Red-first for the python scoper: the base's code under the head's tests, judged from the JUnit file

`python-red-first` · Task · feature, gate, docs · draft

Decision record: [Sketch](decision-python-red-first.md)

Depends on: [`go-kind-literal-reach`](design-go-kind-literal-reach.md)

Filed from the Sketch `python-support`; rewritten against the language table (`language-as-config` D9, 2026-12-05).

Takes: D4 whole, and D5's steps for a gate run.

- A red-first kind `python-checkout` (new), declared as `langtable.RedFirstPythonCheckout`
  with its name in `redFirstKindNames` in `internal/langtable/langtable.go`.
  It is registered in `redFirstKinds` in `internal/gatecli/redfirst.go`,
  and the python row of `internal/langtable/languages.yaml` names it in `red_first` in place of `none`.
  `docs/languages.md`'s kinds table gains its red-first line.
- It runs as `dotnet-checkout` does in `internal/gatecli/redfirstdotnet.go`:
  it exports the merge base's tree, keeps the head's text of the test-side directories and the kept files,
  and runs only the changed tests, once.
- The worktree's `.venv` is linked into the checkout through `internal/fslink`.
  Red-first runs no shared build, as the python row's `red_first_shared_build: false` says.
- `internal/pythonimpact` names the changed tests and their node ids,
  and the tier's `{targets}` renders those node ids.
- Each tier run of red-first sets `tierRun.junitFile` (`internal/gatecli/tiers.go`)
  to a file of its own in red-first's temporary directory, outside the checkout,
  and the gate keeps that file after counting.
  The python judge reads its verdicts from that file through `readJUnitResults` (`internal/gatecli/junit.go`),
  at any exit code, since the call's exit reads pytest's exit 5 as 0.
- lym finds and runs no interpreter, and red-first reaches the `.venv` through its link.
  The documented setup is `docs/python-hub.md`'s, outside this task.

Delivers: lym gate red-first judges a bug run on a python hub red or green,
from the base's code under the head's changed tests.

Exports: `pythonimpact.ChangedTests`, `langtable.RedFirstPythonCheckout` and its `redFirstKinds` entry in gatecli
(`redfirstpython.go` beside `redfirstdotnet.go`).

The part changes these packages:

- internal/pythonimpact (about 450 changed lines)
- internal/gatecli (about 600 changed lines)
- internal/langtable (about 15 changed lines)
- docs (about 5 changed lines)
