```yaml
lens: fix-consistency
outcome: reported
```

No findings.

- One grep for stale "one-hour subagent cache" and "subagents run the gate" wording, and for other `appendPromptText("", nil)` callers, found no stale twin. The remaining `1h` hits are test rows where the role's TTL is 1h, so they stay correct.
- `doc.go:331` ("Only a subagent whose prompt cache is one hour is exempt") agrees with the new `doc.go:332` sentence and the added no-board sentence.
- `docs/overview.md`, the `writeOpenFiles` doc comment, `stencils.go:60` and the test helper's doc comment all match the code, which gives the gate rule when the TTL is not `1h`.

Tool calls:
1. grep over `.go`, `.md` and `.yaml` files for stale one-hour or subagent-gate wording and `appendPromptText("", nil)` callers. My context held only the files I edited, not the rest of the repository.

No throwaway repositories created.
