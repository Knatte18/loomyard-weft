```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix's change set for stale cross-references and unpropagated twins (lens fix-consistency).

**Findings**

1. **LOW**: `contracts/stencils/orch/orch-template-restart.md` line 3 is stale against the new marker.
   - The line reads "The resumed session keeps its context, role and skills, so the pointer asks for no reread and no skills are loaded before it."
   - The fix made the pointer ask for a reread when `reread` is set (a role file newer than the launch, or a phase inside a cycle).
   - The marker text in line 5 now describes both causes, so lines 3 and 5 sit side by side and disagree on the unconditional "no reread".
   - Line 3 should say "asks for no reread unless the marker is set".

2. **LOW**: `internal/orchengine/prompt_test.go:161` names its row "restart after a role change".
   - `RenderRestartPrompt(dir, testRolePath, true)` now means a reread for either cause, a role change or a cycle.
   - The row name is narrower than the parameter it exercises.

3. **LOW**: `internal/orchengine/doc.go` (lines 36-50, read) never says that a resume of a recorded session types the restart pointer, and it names no restart stencil.
   - The package doc is silent here both before and after the fix.
   - It says a launch with a recorded session picks a fresh prompt only when the resume fails, which still holds, so nothing in it contradicts the fix.
   - I count this a non-finding; it is noted only because the doc also states "Every fresh launch prompt is a one-line pointer to the orch role file".

No stale `role_changed`, `restartRoleChangedMarker`, `ReportsWhetherItWroteAFile` or two-value `RenderRoleFile` callers remain. The grep over `.go`, `.md` and `.yaml` files found none. The `stencils.go` embed and registry entries for the restart stencil are unchanged and agree.

**Tool calls**
1. One `grep` for the old names and the `RenderRestartPrompt` and stencil references across the repository, plus `sed` on `doc.go` lines 36-50. My context lacked a repository-wide search for leftover twins, and `doc.go` was never read.

No throwaway repositories created.
