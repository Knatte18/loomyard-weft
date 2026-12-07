```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix's change set against its siblings.

1. **MEDIUM**, `internal/gatecli/doc.go:462`, the twin of the rewritten rerun lines (doc.go:96 and 289-291).
   - **Summary:** "The build step holds its slots for at most `gate.build.timeout_min`" no longer holds.
   - **Evidence:** `runBuild` calls `runBuildOnce` twice inside the same tier holds. Each call makes a fresh `withTimeoutMin` from its own start, with `rerunDelay` between them. The bound is therefore up to twice `timeout_min` plus the delay. Neither the review nor the fix updated this line.

2. **LOW**, `internal/gatecli/build.go`, `runBuild` doc comment, against the added `e.buildDone = false`.
   - **Summary:** the comment still says "A build whose shell started is marked done, so no later tier runs it again". It ties "stays undone" only to "when the shell could not start".
   - **Evidence:** on a refused rerun the first shell did start, yet the build is now left undone and a later tier runs it again.

3. **LOW**, `_lym/landing/summary.md`, the F9 rewrite.
   - **Summary:** the new "The crash was seen once, and the same tree passed later." sits under the untouched "A .NET build sometimes aborts…".
   - **Evidence:** "sometimes aborts" claims recurrence that the rewritten line no longer supports. F9's fix asked for no claim beyond one sighting and a later pass.

4. **LOW**, `_lym/landing/summary.md`, `## Tests`, first bullet.
   - **Summary:** it still describes the live-flow step as only the crash-once flow.
   - **Evidence:** the step now also asserts exactly one passing build summary line. It also drives a build that crashes twice: exit 134, two builds, no tier run, and tier0 blocked by the rerun's log.

Tool calls:
- `sed -n` on `internal/gatecli/doc.go` lines 458-466 and 542-548: my context held only grep hits for the build's slot and timeout bounds, not the surrounding text.

No throwaway repositories created.
