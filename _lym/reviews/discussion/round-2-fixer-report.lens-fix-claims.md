```yaml
lens: fix-claims
outcome: reported
```

I checked the sentences the fix added or rewrote against the code at HEAD. Every claim holds except one.

1. **MEDIUM** — D3 Bound, "the row on an entry's profile and project keeps the orch from reaching those keys through a profile or a project", together with the new row "set an entry's profile, or move an entry into a project, whose run_settings set beam.autonomy or a triage key".
   - **Summary:** the row covers only a project whose own run_settings set the keys. A project whose ancestor project sets them escapes it, so the Bound claims more than the row gives.
   - **Evidence:** `pattern/PATTERN-config-layers.md:133` says "The chain runs from the entry through its project and on up to the root, then P0, the prime". `:152` says "A task moved to another project reads the new project's chain".
   - **Consequence:** the orch could move an entry into a child project whose parent project sets beam.autonomy `full`, and the row's wording would not catch it. The row would need to read "whose chain sets" rather than "whose run_settings set".

The other claims hold:
- **F23 (D2):** the worktree and run_settings renames match text alone. They assert `values[key].(string)` and `beam[key].(string)` (`internal/dobbyengine/reinterpret.go:321`, `:366`). `CarryAutonomyFull` compares an `any` from `ownTaskSetting` (`internal/dobbyengine/tasksetting.go:259`) with a string constant. The beam check takes the old levels as booleans (`internal/dobbyengine/config.go:350`).
- **F20 (D3):** the widened accept row matches what `fullAutonomyAcceptHold` holds at full: an open BLOCKING finding, a red live gate or an input that could not be read.
- **F22 (D5):** `orchengine.RenderRoleFile` (`internal/orchengine/prompt.go:103`) and `configengine.KeyName(module, path)` (`internal/configengine/config.go:106`) both exist.
- **F21 premise:** Seed-Child rewrites the pair's local layer to the task's run settings (`pattern/PATTERN-config-layers.md:61`), and a run profile carries `run_settings` (`:163`).

I created no throwaway repository.

Calls made:
- A grep for `RenderRoleFile`, `KeyName`, `ownTaskSetting`'s return type and the config-layers chain rules: my context did not hold those symbols' signatures or the pattern text.
- A grep of `pattern/PATTERN-config-layers.md` for Seed-Child and profiles: my context did not hold how a profile reaches the local layer.
