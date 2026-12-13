```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the correctness of the fix's changes (the step 5 and step 10 polls, and the Plan-Review rubric sentence).

**MEDIUM**: `loom-rubric-plan-review.md`, "A config value against its key's limits": on a hub without lym's code, the new "against the limits the key's template comment states" clause cannot be carried out for the key it is meant to cover.

Evidence, as the fixer established it:
- `lym config claude --resolved` replaces a scalar key's template comment with `# template` (`internal/yamlengine/layers.go:682`), so `keep_warm_cap: 250s # template` shows no floor.
- `--print` errors on an unconfigured module.
- The hub's `claude.yaml` holds only overridden keys.
- The template is not in the foreign repository.

A Plan-Review agent there has no read-only way to see "at least 60s". This is a step that cannot be carried out, so F2's gap stays open for this example.

The test code has no findings:
- **Step 5:** when the cap passes, `tentedLoomStep` reports the `RunKind` error through `output.Err` (`internal/loomcli/tented.go:110-113`). Exit 1 and `"ok":false` still hold, and the result poll then reads the outcome. A read error ends the poll early and fails the assertion. A timeout leaves an empty outcome and also fails it.
- **Step 10:** the cap error names `lym shuttle join`, so the call's assertion holds. `hub.list` runs on the test goroutine inside `awaitCondition`, so its `t.Fatalf` is valid. Moving the sibling-pane check after the poll keeps it after the runner's start.

Tool calls:
- `grep` for `ErrJoinCapPassed` and `KindLoomStep` in `internal/loomcli`: my context did not show how a tented loom step handles the join error.
- `sed -n 90,150p internal/loomcli/tented.go`: that error path was not in my context.
