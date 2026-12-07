```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the F1, F6, F7 and F8 searches over the whole set of sites.

Findings left unchecked: F2, F4 and F5 have no set premise beyond the single site each, so I ran no search for them. F3 was not fixed (decision class).

1. **LOW** (F6). Changed text: `internal/gateslot/tiers.go` `TiersValue`, which now renders the language line alone for a hub with a scoper and no tiers.
   Summary: sibling comments still say the value is `none` whenever no tier is declared.
   Evidence:
   - `internal/websterengine/beginbatch.go:108` ("it is "none" when no tier is declared")
   - `internal/websterengine/render.go:128` and `:198` ("it renders "none" when no tier is declared")
   - `internal/websterengine/recoverbatch.go:86` ("It reads "none" when no tier is declared")
   - `internal/loomengine/plan.go:85` ("or "none" when no tier is declared")

   The fix updated only the twin in `contracts/stencils/loom/loom-template-plan.md`.

2. **LOW** (F8). Changed text: the "no `gate.build` declared" refusal added to `docs/python-hub.md`, `docs/typescript-hub.md` and `internal/gatecli/doc.go`.
   Summary: two other places that list when the check exits 1 still omit that case.
   Evidence:
   - `internal/gatecli/redfirst.go:121`, the Long help: "when the build the run needs fails or makes nothing to link"
   - `internal/gatecli/redfirstcheckout.go:115`, the doc comment of `run`: "when the worktree holds no installed packages and the build step fails or makes none"

F1: no findings. The one list of non-tier holders is in `internal/gateslot/doc.go`, which is updated, and both PATTERN files point to it. "Outside the gate's slots" is gone.

F7: no findings. The other "counts as failing" sentences are scoped to Go or .NET, or already hedged (`contracts/stencils/darn/darn-template-write.md:125`).

Tool calls (3):
- grep for non-tier holder lists: my context lacked the sites outside `gateslot`.
- grep for "none when no tier" and `TiersValue` readers: my context lacked the comments in `websterengine` and `loomengine`.
- grep for the build-failure and "counts as failing" sentences: my context lacked the repo-wide set.

No throwaway repositories created.
