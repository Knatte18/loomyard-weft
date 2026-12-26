```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the board entry's goal points.

**Decisions**

The decision record alone is the answer key. It has no `Added after Discussion` entries and no rulings.
- G1: state the limit where a board entry is written, so that no entry asks a run to add or remove a sandbox worktree.
- G2: the place the entry points at is `internal/boardengine/outsidesteps.go`, which already tells an entry's writer what a run may do on a sandbox hub.
- G3 (exclusion): do not let a task session add or remove sandbox worktrees.

**Per change**

| Change | Traces to |
|---|---|
| `outsidesteps.go:62-69`: new step with a phrase group and a `lym fabric add\|remove` group | G1, G2 |
| `outsidesteps.go:62`: the step name says "(a sandbox hub included)" | G1. It states the limit for the sandbox case, beside a warning that lists what a run may do there |
| `outsidesteps.go:1-6`: file header, and `:74` doc comment | Forced by the new step |
| `doc.go:739-743`: "Steps outside a run" | Forced by the new step |
| `outsidesteps_test.go:20-22`: `allSteps`, `worktreeStep` and `everyStep` | Forced by the new step, so the every-step case still covers every step |
| `outsidesteps_test.go:62-66`: row `FabricAddCommandOnASandboxHubWarns` | G1. It is a row in the existing table, not a new test |

- The step covers any other hub, while the entry names only the sandbox hub. This is not extra scope: the guard refuses both cases (`internal/fabriccli/roleguard.go:351-390`), and the step uses the file's existing `otherHubPattern`.
- No change traces to nothing.

**Per decision**

- G1: built by the new step, which reaches the writer through the existing `StepsWarning` of the board writes.
- G2: built in the named file.
- G3: held. The diff touches only three files in `internal/boardengine`, and neither `internal/fabriccli` nor `internal/sandboxhub` changes. The board entry lists `internal/fabriccli` under `touches`, but no goal point asks for a change there.

**Findings**

None.

**Tool calls**

None made. No throwaway repository created.
