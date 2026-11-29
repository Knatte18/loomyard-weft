```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F2–F4 change set agrees with its surroundings.

1. **LOW**: `_lym/landing/summary.md`, `## Tests` (lines 28-30). The change description's account of the test is stale.
   - It says the row pins "a done batch with deviations, departures and two renames, and for a done batch whose digest lists none of them".
   - The row in `internal/websterengine/template_test.go` now has three renames, one with a line break in its reason, and a third `failed` batch that must render as a bare status line.
   - Only the `## What changes` bullets were updated, so neither new behaviour appears under Tests.
   - Fix: say three renames, one with a line break collapsed to a space, plus a `failed` batch that keeps the bare line. Then rerun `lym loom validate-description`.

2. **LOW**: `contracts/stencils/webster/webster-template-master.md:71`, next to the changed line 70. "so a batch an earlier session recorded needs no digest of yours" is now broader than what the code renders.
   - Line 70 and the guard `bs.Status == DigestStatusDone` give indented lines to `done` batches only.
   - A `stuck`, `dead` or `failed` batch recorded by an earlier session has none.
   - Line 355 already says "a batch already `done`".
   - Fix: "so a `done` batch an earlier session recorded needs no digest of yours".

I found no other stale twin. The `RenderProgress` doc comment, line 355, line 131 and the `## What changes` bullets agree with the guard. The search hits for "pattern departures" elsewhere (`beginbatch.go`, `weaverengine/verify.go`, `webster-body-implementer.md`) are separate renderings that don't depend on the progress lines.

Tool calls:
- `git grep` over the repository for mentions of the progress departures, to find twins my context didn't show. It failed on the pathspec syntax and returned nothing.
- The same `git grep`, corrected and limited to `internal`, `contracts`, `docs` and the PATTERN paths, for the same reason.
