```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1–F4 change set for consistency with its surroundings (lens fix-consistency).

**LOW — `internal/shuttlecli/manifest_test.go`, `TestManifestEngines_CodexPrepareRunsNoHookOrProbe`**
- The F4 fix narrowed the doc to "the hook did not run", but the test name still claims `NoHookOrProbe`.
- The name now promises more than the assertions prove. The sandbox item holds `workspace-write` under a real probe too, and a probe that cannot start `codex` refuses the launch (`codexengine/sandbox.go:78`), so nothing here shows the probe stayed unrun.
- Evidence: the new doc line "so the hook did not run, and the configured workspace-write sandbox" against the unchanged function name.

**LOW — `internal/shuttleparity/seats_test.go`, `newParityFixture`'s `files` map (the `codex`, `claude` and `language` entries)**
- F1 moved only the gate layer onto the module's own writer. The same map still hand-writes `codex.yaml`, `claude.yaml`, `language.yaml` and the Codex local and board layers as YAML literals.
- Those are the same hand-written stand-ins that F2 removed from `manifest_test.go`, so the twin in the neighbouring fixture was left as it was.
- The review did not flag them, and the `newParityFixture` doc still describes the codex layer as hand-written ("The codex.yaml layer sets codex.sandbox_mode auto and the skill root").
- This is a leftover, not a defect of the fix itself.

I found nothing else inconsistent.
- The `newParityFixture` doc about the gate layer still holds.
- The `strings` import is still used by `addSkills`.
- The new imports match their uses.
- The gate run passes for both packages.

No throwaway repositories created.
Further tool calls: none; my context already held every changed file and the review.
