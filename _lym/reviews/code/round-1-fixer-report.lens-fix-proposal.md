```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 and F2 proposals that were applied as proposed.

1. **LOW: F1 lets a ruling be recorded on an open scope, and nearby text still says rulings happen only after the scope closes.**
   - **Case:** a hardener run at Describe, called with `--no-change`. It now writes a ruling although the run's scope never closes, since the recipe has no Code-Review segment.
   - **Landing output:** `rulingsSection` (`internal/loomcli/ruling.go`) then prints "The calls made on the run once its scope closed:" above that ruling, which is false for this run.
   - **Other stale text:**
     - The `ruling.go` file header says it records a call "once its task's scope closed".
     - The `rule` help opens with "once its task's scope closed, from its first Code-Review round on", and its `Short` line says the same. The "except at the Describe row" sentence added further down contradicts that opening.
     - In `contracts/specs/loom-run-calls-spec.md`, the Describe bullet sits under "While the scope is closed:". A hardener parent following line 103 ("a decision while the scope is open") is therefore led to `decision add` at Describe.

I built no breaking case against F2. The appended clauses contain no `%` verb, leave the test's quoted text intact and are accurate on the recipes that reach them.

Outside this lens: on a hardener run, `decision add` at Describe is still accepted and notifies the agents. The F1 proposal did not cause that and did not change it.

Tool calls: none.
