```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out as proposed (F1, F4, F5, F6, F7).

**LOW: F7, `reworkHeadStage = "read the plan committed at HEAD through git"` (`internal/loomshed/plancontext.go`)**
The review's premise is false for this half of F7: the rework read runs no git subprocess. `ValidateReworkPlan` reads through `committedAnchoredReader`, which calls `fabricengine.CommittedAnchoredFile`. That function uses `gitrepo.CurrentSHA` and `FileAtRevision` (`internal/fabricengine/committedfile.go`). Both go through `readGoGit` (`internal/gitrepo/gogit.go:214`), which is in-process go-git.
- F7 was about naming checks that wait on a subprocess, so "through git" now suggests a wait that does not exist.
- The old wording, "read the plan committed at HEAD", was accurate.
- The `patternStage` half holds: `patternlint.readOverview` runs `gitexec.Run ls-tree`. It reaches that only when `PatternBase` is set and `PATTERN.md` exists (`internal/loomshed/patternplan.go:44-55`).
- The fixer's commit message on `8baf8263b` repeats the claim for both stages.

**LOW: F4, `**Blast radius:** planglyph` (`_lym/landing/summary.md`)**
The proposed word names less than the diff can break, now in the other direction.
- `contracts/specs/loom-final-summary-spec.md:42` defines it as "one word naming what breaks if the change is wrong, such as a module, a role or `board`".
- A defect in the stage reporter breaks `lym loom validate-plan`, for example by hanging in `end()` or writing stage lines into the envelope stream. That code is in `internal/loomcli`, and the stage names are in `internal/loomshed`; `planglyph` covers neither.
- F3's fix widens that exposure, because the reporter is now built in every binary.
- `contracts/stencils/loom/loom-rubric-code-review.md:115` makes a too-narrow radius a finding.
- A word covering both the loom verb and the webster and weaver gates, such as `gates`, avoids both omissions. The weight of this one is a judgement call.

No case against F1, F5 or F6:
- **F5:** with the slot held, every exit from `Acquire` after the 20ms deadline is the `ctx.Err()` wrap, short of an unrelated I/O error.
- **F6:** that wrap uses `%w`, so `errors.Is(err, context.DeadlineExceeded)` matches it, and the limit and directory errors do not match.

Tool calls (5 of 6):
1. `sed` of `internal/gateslot/pool.go`: the context held only the review's citation of `Acquire`, not its code.
2. `grep` for the stage strings, `OverviewAt` and the `gitrepo` read functions: their bodies were not in context.
3. `grep` for "blast radius": the field's definition was not in context.
4. The same `grep` call batch as 2 and 3 covered no further files; call 4 was a `grep` of `readGoGit`, `patternPlanFindings` and `ValidateReworkPlan`: none of these bodies were in context.
5. None beyond these four calls; the count is 4 of 6.
