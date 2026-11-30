```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the correctness of the code changed by the F2 fix (`4de5e7183`).

**Findings**

1. **LOW**: `internal/shedverbs/loop.go`, the `LoopSpec.ChildFlags` comment ("the step flags every child of the loop carries").
   - **Summary:** the exported `RunUntilStop` entry does not enforce this; the comment holds only if its caller appends the flags itself.
   - **Evidence:** only `stepCmd` appends them (`argv := append(childArgv(cmd, args), spec.Loop.ChildFlags...)`). `RunUntilStop` passes the caller's `argv` straight to `runUntilStop`, and `battencli`'s `driverStep` appends `c.spec.Loop.ChildFlags` by hand.
   - **Effect today:** none. The other in-process caller, `internal/loomcli/drivewiring.go:389`, arms no child flags. A later caller that armed them would hand its keeper an argv without them, so the keeper and its children would arm without them.

No other defects found. What I traced:
- **Argv chain:** from waiter to keeper to loop to child, each carries the flag exactly once. `--until-stop` run from the CLI also works.
- **Shared flag field:** `run` and `step` both bind `c.resumeParked`, and both default to false, so neither registration disturbs the other.
- **Pre-step refusal:** an undriven run is refused with kind `bootstrap` before the act rule answers.
- **Loom side:** the same defect does not recur there. The act-rule gate (`refuseRestart`) is called only from `start.go` and `resume.go`, so `loom step` under the child's driver is not refused for a parked run.
- **Respawn count:** each step process of a resume pass now resets it once. A further step follows only a verdict from Run-Shed, mostly a child state change, which restarts the count anyway, so this is not a finding.
- **Tests:** per the parent's red check, each added assertion failed with its code broken.

I did not check whether any test outside the four gated packages enumerates `batten step`'s flags; the new flag is hidden.

**Tool calls**
- One grep over `internal/loomcli` for the act-rule gate callers, plus the `RunUntilStop` callers across `internal`. My context lacked the loom step and drive gating and the list of other callers.
