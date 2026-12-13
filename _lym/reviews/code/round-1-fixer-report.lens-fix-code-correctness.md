```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of this round's fix change set.

No findings.

- **F4:** A failed closing pull (an error, or an error outcome) becomes an outcome and the flow continues. A skipped pull is also covered. Each is wrapped with `%w` and stays `squashed`, and a clean pull returns a nil error. `fabricengine.Squash` and the dobby adapter in `internal/beamcli/dobbyprime.go` only pass the error on. The test row failed with the wrap removed.
- **F5:** On an `UpdateState` failure the event and the log line are written and the error is returned, whether or not `mutate` ran.
- **F1 and F9:** The moved switch assertions and the stray-ref check failed under their breaks in both layouts, and passed once restored.
- **F6, F7, F10, F11:** These are comment and prose changes, and they agree with the code I checked.

Tool calls:
- `grep` of the board pull runner and the `.Squash(` caller: neither body was in context.
- Read of `internal/fabricengine/hubpull.go`: needed to see how the closing pull fills `Pulled`.
- `grep` of `Bolt.Pull` in `bolt.go`: needed to see which skips and errors the pull returns.
- `grep` of `runRule` in `executor.go`: needed to see whether an action error aborts the rule.
- Read of `internal/fabricengine/executor.go` past that match: the action loop was cut off in the `grep`.

No throwaway repositories were created.
