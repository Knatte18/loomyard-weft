```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix change set.

1. **LOW**: `docs/overview.md:1098-1099`, "…refuses every other form but a write of the grant list, / and it writes the file with no git, since agents write the Bolt checkout…"
   - The inserted clause makes the grant list the nearest antecedent of "the file", though the sentence means the switch file.
   - The grant list file is outside the hub, and no board sync commits it.
   - Naming "the switch's file" there closes it.
2. **LOW**: `internal/areacli/configarea.go`, `hubOfWorkingDir`, the new `AnchorGateError` branch
   - The twin at `internal/areacli/init.go:82-84` still appends "way forward: run it from a worktree of the hub" to the same `lymcwd.Resolve` error.
   - `lym area init` from a subdirectory of a worktree therefore still gets the misleading second way forward that F9 describes.

I found no other disagreement. The grep showed no leftover "calls tenter" or "waits on tenter" text, and no reference to the deleted `ShowPrintsTheGrantsAndTheirContract` subtest.

Tool calls:
- One `grep` over the Go, Markdown and YAML files for twins of the changed wording, because my context held only the changed sites and an earlier, narrower search.

Throwaway repositories created: none.
