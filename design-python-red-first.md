# Red-first for the python scoper: the base's code under the head's tests, judged from the JUnit file

`python-red-first` · Task · feature, gate · draft

Decision record: [Sketch](decision-python-red-first.md)

Depends on: [`pytest-counter`](design-pytest-counter.md)

Filed from the Sketch `python-support`.

Takes: D4 whole: the python row's red-first mode set to checkout (updating the D1 test's python row), test-side directories and the kept files, the worktree's .venv linked into the checkout through fslink, no shared build in red-first, pythonimpact's changed-test names and node ids, a JUnit file per invocation kept after counting, and the python judge's verdicts read from that file at any exit code. D5's steps for a gate run: lym finds and runs no interpreter, and red-first reaches the .venv through its link; the documented setup is python-hub-docs' part of D5.
Delivers: lym gate red-first judges a bug run on a python hub red or green from the base's code under the head's changed tests.
Exports: pythonimpact.ChangedTests and the python red-first mode in gatecli (redfirstpython.go beside redfirstdotnet.go)

The part changes these packages:

- internal/pythonimpact (about 450 changed lines)
- internal/gatecli (about 650 changed lines)
- internal/gateslot (about 10 changed lines)
