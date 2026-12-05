# The pytest counter reads JUnit XML results, on this machine and returned from the farm

`pytest-counter` · Task · feature, gate, farm · starting · Worktree-Create

Decision record: [Sketch](decision-pytest-counter.md)

Depends on: [`python-scoper`](design-python-scoper.md)

Filed from the Sketch `python-support`.

Takes: D3 whole: counter pytest with results junit and {args} in gateslot's tier validation; the gate's --junit-xml word at the front of {args} and the refusal of the call's own --junit-xml/--junitxml (beside trx.go's vstest handling in gatecli); exit 5 judged as 0 with zero tests; the farm request field asking for the file, the hub-rendered --junit-xml="$LYM_JUNIT_FILE" word with the variable's name one farmwire constant, the farm setting it in the run's final env, results-chunk frames of at most MaxChunkBytes ahead of the RunResult, the 32 MiB cap, farmBar keeping a multi-invocation junit tier local, and no verdict for a missing or oversize file.
Delivers: A tier with counter: pytest and results: junit counts pytest runs from the JUnit file, on this machine or on the farm.
Exports: the JUnit XML reader and the pytest counter in gatecli, a way for a caller to give the gate's --junit-xml its own file and keep it after counting (python-red-first uses it), farmwire's JUnit variable constant, results-chunk frame and request field

The part changes these packages:

- internal/gateslot (about 60 changed lines)
- internal/gatecli (about 750 changed lines)
- internal/farmwire (about 200 changed lines)
- internal/farmserve (about 300 changed lines)
