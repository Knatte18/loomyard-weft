```yaml
lens: code-affected-set
outcome: reported
```

Task: review the affected set (lens code-affected-set) of the raddle-wait rule and the render-warning change.

**Per change: what it affects, and whether the diff covers it**

1. **A render failure after the save no longer returns an error** (`board.go`, in `boardCriticalSectionRollingBack`)
   - `Board.Rerender` (`board.go:479`), the `lym board rerender` verb (`boardcli/cli.go:440`) and `refreshBoardAfterWrite` (`configcli/configcli.go:849`) are not covered: the one verb whose purpose is the render now reports success when the render fails (finding 1).
   - The doc comments in `doc.go`, at `runsettings.go` (`RewriteEntrySettings`) and on `boardCriticalSectionRollingBack` are covered.
   - Existing tests are covered: none asserts a render error.
2. **`checkRaddleWaits` refuses a new wait on an open raddle task** (`sketch.go`)
   - The CLI's promote, `set-deps` and upsert paths are covered.
   - Rename is covered: `renameSlug` (`rename.go:100-112`) rewrites `depends_on` in `loaded`.
   - Reopen is covered.
   - The promote help's example and field doc (`cli.go:245`, `cli.go:251`) are not covered (finding 2).
   - The second way forward in `sketchRefusedNotice` (`loomcli/wiring.go:309`) is not covered (finding 4).
   - Raddle filing's repointing of dependents (`raddlefile.go:227-234`) is not covered (finding 5).
   - The web promote (`boardserve/write.go:177`) is not covered (finding 6).
   - `MakeSketch` and `sketchOf` are covered: `withoutRunFields` clears `depends_on`.
   - `SketchPromoteCommand` and the refusals that name it are covered: the new refusal follows them with a way forward that works.
   - The PATTERN refusal-way-forward entry is covered: the refusal names a way forward, and no step agents' settings deny.
3. **Texts: SKILL.md, promote help paragraph, orch role, autonomy notice**
   - SKILL.md is covered.
   - The autonomy notice is covered: its opening "bar the two cases below" still has two cases.
   - The orch role is partly covered: it disagrees with the notice on when a Sketch's promotion happens (finding 3).
   - The raddle and darn stencils, heddle's `board-policy.md` and the triage stencils are covered: none asks for a wait on a Sketch or raddle task.
4. **Commit messages and departures:** covered. Both commits carry a `Root-Cause:` trailer that names the defect, and none carries `Pattern-Departure:`.
5. **Declared PATTERN changes:** none are declared, so nothing applies.

**Findings**

1. **BLOCKING · design** · `internal/boardengine/board.go:271-275`, reached through `Board.Rerender` (`board.go:479-484`)
   - `lym board rerender` now prints success and exits 0 when the render fails.
   - The new warning names that same verb as the fix, so the only recovery it offers fails silently.
   - The verb's error branch (`boardcli/cli.go:440-442`) and configcli's warn-on-failure (`configcli/configcli.go:848-853`) can no longer see a render failure.
   - Evidence: `board.go:479-484`, `cli.go:440-443`, `configcli.go:840-854`.
2. **MEDIUM · consistency** · `internal/boardcli/cli.go:251`
   - The diff rewrote the promote help's Sketch paragraph but kept the example `lym board promote '{"handle":"S3","depends_on":["other-task"]}'`.
   - S3 is a Sketch handle (SKILL.md: "by its handle such as `lym board promote S3`"), so the help now shows a command the new rule refuses.
   - Evidence: `cli.go:245-251`, `SKILL.md:137`.
3. **LOW · consistency** · `contracts/orchrole/orch-role.md:214`
   - The orch role says to promote "once what it waits for has landed", which still holds a Sketch's promotion back.
   - The autonomy notice (`autonomy-kind-notice.md:6-8`) says to promote at once with no `depends_on`, and the answer key says a raddle task never waits.
   - The two texts disagree on whether a Sketch's promotion waits.
   - Evidence: `orch-role.md:212-216`, `autonomy-kind-notice.md:5-8`.
4. **LOW · design** · `internal/loomcli/wiring.go:309`
   - The second way forward in `sketchRefusedNotice` is `lym board upsert '{"slug":..,"recipe":"raddle"}'` on the draft task.
   - `checkRaddleWaits` now refuses it whenever the task still holds a `depends_on`, for example a done dependency not yet pruned: the task did not hold that wait as a raddle task before.
   - The notice does not give `"depends_on":[]` the way its Sketch alternative does.
   - Evidence: `wiring.go:309`, `sketch.go:150-153`.
5. **LOW · design** · `internal/boardengine/raddlefile.go:227-234`
   - Filing moves every open dependent of the run's entry onto the sink parts.
   - An open raddle task that already waited on the run's entry, a wait from before the rule, gains new slugs.
   - `checkRaddleWaits` then refuses the whole filing, with a refusal that names another entry.
   - Evidence: `raddlefile.go:227-234`, `sketch.go:150-155`.
6. **LOW · design** · `internal/boardserve/write.go:177`
   - The web promote calls `PromoteTo(slug, "", "", nil)`, so a Sketch whose note carries `depends_on` keeps it and is refused.
   - The refusal's way forward, `"depends_on":[]`, is one the web caller has no means to give.
   - Evidence: `write.go:177`, PromoteTo doc at `board.go:668-671`.

I created no throwaway repositories.

Tool calls:
- grep for tests that assert render errors or rollback, for users of the autonomy stencil, and for texts that pair promote or Sketch with `depends_on`: the manifest had no search of tests or docs beyond the diff.
- read of the promote help at `cli.go:236-253`, the Sketch handle letter, the `KindNotice` users and the refusal-way-forward background: the manifest grep showed `cli.go:251` without its surrounding help.
- grep of loomcli's doc and peers for Sketch and promote wording, and of the board docs for rerender: the removed notice text named `lym loom peers`, which the manifest had not read.
