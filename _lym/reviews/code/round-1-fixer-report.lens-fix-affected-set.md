```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of the sets behind F1 (cycle phases) and F2 (renamed marker, signature callers, comment sites).

No findings.

- **F2, signature and marker callers:** a repo-wide grep finds no `role_changed`, `restartRoleChangedMarker` or `since the session read` left outside the review files. The only `RenderRoleFile` calls are `start.go:877`, `resumecontext.go:32`, `watcher.go:211`, `prompt_test.go:86` and `:128`, and `start_test.go:1639`. All use the error-only signature. The `RenderRestartPrompt` callers (`start.go:959`, the two `prompt_test.go` rows, `start_test.go:1690`) all pass the renamed `reread` flag.
- **F2, comment sites:** the four named comments (stencil header, marker const, `RenderRestartPrompt`, `RenderRoleFile`) are reworded. The `launchOrch` and `resumeOrch` docs are also reworded.
- **F1, phase set:** `state.go:69-75` has five phases. `PhaseIdle` and `PhaseHandoffRequested` leave the role in context, and the other three are in `inCycle` at `start.go:926`. The set is covered.
- **Callers:** `launchOrch` has the one caller (`start.go:886`) and `resumeOrch` the one (`start.go:927`), both updated.

Not checked: the `doc.go` lines (40 and 44) that name `RenderRoleFile` do not describe a change report, so I left them alone.

Calls:
1. grep for the old and new names across `.go` and `.md`: no tool output showed where the renamed or reverted symbols still appear.
2. grep for the callers of `RenderRestartPrompt`, `resumeOrch` and `launchOrch` plus the `Phase*` uses: I needed the full caller list.
3. Read `internal/orchengine/state.go:60-85`: I needed the complete phase set, which my context lacked.

No throwaway repositories created.
