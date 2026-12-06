```yaml
lens: fix-consistency
outcome: reported
```

Task: check the round-1 fix change set for consistency with its surroundings (lens fix-consistency).

No findings.

- The spec row at `contracts/specs/loom-parts-spec.md:100` matches `internal/planparser/exportname.go:20`, which says the file-unit refusal applies only under the go plan kind.
- `loom-plan-spec.md:268` and `loom-plan-checks-spec.md:125` describe the plan-level check and still hold. The csharp spec's mention at line 80 and the stencil's wording at `loom-block-plan-overview.md:31` are Go-plan guidance and don't contradict the change.
- The edits to `validate.go`, `wiring.go` and `tierrun.go` are already in my context, so I did not re-read them.

Calls made:
1. `grep` for "default language" and "handle-malformed" across `.md`, `.go` and `.yaml` files, excluding tests and `_lym`/`.lym`. I wanted to find any other statement of the old language rule that the fix left behind, and my context had no repo-wide view of that.

I created no throwaway repositories.
