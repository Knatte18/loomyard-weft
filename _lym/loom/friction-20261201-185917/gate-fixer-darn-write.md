# Running the darn-write gate after a comment-only fix

The first `lym gate test --gate darn-write` finished `tier1` with no failures, then exited 1 with `cannot acquire a gate slot`.
The reason was that `_bolt/_lym/config/gate.yaml` held a `gate.gates.code-burler-fix` scope the loader rejected.
Running the same command again passed, at the cost of one more `tier1` run.
