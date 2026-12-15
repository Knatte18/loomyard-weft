```yaml
lens: fix-code-consistency
outcome: reported
```

Lens: fix-code-consistency. I checked whether the F5 stale-wording set (recipe default for a task naming no profile), F6 (first-start refusal naming tapestry) and F2 (the template's `docs`, `research` and `driver` profile lines) were covered across the repository.

Finding:

- **LOW**: `internal/boardcli/cli.go:491` still says "defaults maps a recipe to the profile its task takes naming none". That is now false for a discussed task, which takes `light` when `light` holds a block for the recipe. It is the same stale rule F5 fixed in seven other places (`internal/runprofile/doc.go:18`, `internal/runprofile/template.yaml:7`, `internal/battenshed/deps.go:36` and `:370`, `internal/fabriccli/roleguard.go:170`, `internal/boardengine/render.go:1009`, `docs/overview.md:650`). The review's F5 list did not name this site. It is help text, so a reader would notice.

Checked and consistent:

- F6: no other "naming the re-run as tapestry" remains. The other grep hits for "tapestry" describe the empty-recipe default and are unrelated.
- F5: `internal/beamcli/dobbytriage.go:163` already states the discussed-task rule. Line 37 of `internal/battenshed/deps.go` already says a discussed task takes `light`, and `internal/runprofile/doc.go:13` is followed by the discussed exception on line 14.
- F2: no other mention of the `docs`, `research` or `driver` profile rule remains in `contracts/stencils/raddle` or `contracts/specs/raddle-proposal-spec.md`.

Tool calls and throwaway repositories:

1. Grep over `internal`, `docs`, `contracts` and `cmd` for "naming/names no profile", "takes its recipe's default" and similar. I ran it to rerun F5's search across every site, which my context lacked.
2. Grep for "as tapestry" and for `docs`, `research` and `driver` in the raddle contracts. I ran it to rerun the F6 and F2 sets, which my context lacked.

I created no throwaway repositories.
