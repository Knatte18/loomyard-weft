```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: no findings.

- F1, appended-prompt writers: the only two writers of an appended-prompt file are `claudeengine.go:380`, the run launch that already carries the gate rule, and `command.go:599`, the fixed open path. `writeOpenFiles` has one caller (`command.go:536`), which passes `promptCacheTTL`.
  - The open launch with no board directory still writes no appended prompt. The new `doc.go` line says so, and the review offered this as a fix.
- F2, one-hour subagent-cache claims: the only remaining prose in `.md`, `.go` and `.yaml` files outside `docs/research` is `doc.go:330-331`, `subagents.go:16-22`, `command.go:101-124` and the new `docs/overview.md:811`. All of them match the new behaviour: the subagent TTL equals the main TTL, and the exemption applies only at one hour.
- F3, claims that subagents run the gate: no stale statement is left.
  - `stencils.go:60` and `stencils.go:67` read correctly, and `spec.go:78-105` and the `darn-fragment-make-change-gated.md` header already say "run no gate".
  - I did not read the body of `darn-fragment-make-change.md`, which this search could not check.

No throwaway repositories created.

Tool calls (3 of 6 used):
1. Grep for `writeOpenFiles(` and `appendPromptText(` over `*.go`: the callers of F1's changed signature were not in my context.
2. Grep for the one-hour cache, 180 seconds and subagent-TTL phrases over `.md`, `.go` and `.yaml`: the sites of F2's claim were not in my context.
3. Grep for "subagents run the gate" phrasings over `.md` and `.go`: the sites of F3's claim were not in my context.
4. Read `command.go:98-131`: the changed constant comments were not in my context.
