```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check, through the fix-code-consistency lens, whether the round's fixes agree with the code and docs around them, and whether each set-based finding's fix covers every member of its set.

Findings I left unchecked: none. I reran the searches for F1 (callers of `Rerender`), F2 and F4 (promote examples and hold wording in help, skills and contracts), F5 (raddle-upsert ways forward) and F7 (callers of `PromoteTo`).

**LOW — `internal/boardserve/write.go` promote handler (F7 fix): one member of the set is still uncovered**
- **Changed text:** `if found && boardengine.IsSketch(entry.Kind, entry.Types) { dependsOn = []string{} }`
- **Summary:** The web promote clears `depends_on` only for a note that already carries the sketch label. A discussed note whose decision record is stored also becomes a raddle task on promote, so if it carries a `depends_on`, the web promote is still refused. The refusal's way forward, `"depends_on":[]`, is still one the web caller cannot send.
- **Evidence:**
  - `internal/boardengine/store.go:970-972`: `recordHeld := current.Discussed && recordStored != nil && recordStored(current.Slug)` and `if recipe == "" && current.Discussed && (recordHeld || slices.Contains(current.Labels, SketchType)) { recipe = shedrun.RecipeRaddle }`.
  - `store.go:977` adds the sketch label only to the promoted task, so the view entry the handler reads has no sketch label yet.
  - `checkRaddleWaits` (`internal/boardengine/sketch.go:140-160`) then refuses the note's kept `depends_on`.
  - `ViewEntry.DesignFile` / `DecisionFile` (`internal/boardengine/view.go:93-94`) is a field the handler could also read to cover this case.

Everything else agrees:
- **F1:** both callers of `Rerender` (`internal/boardcli/cli.go:440` and `internal/configcli/configcli.go:849`) already handle a non-nil error.
- **F5:** the raddle upsert in `wiring.go:309` is the only such way forward left.
- **F2 / F4:** no other help, skill or contract text gives a Sketch a `depends_on` or makes promotion wait until something has landed. `autonomy-kind-notice.md:6` already says "with no `depends_on`".

No throwaway repositories were created.

Tool calls:
1. Grep for raddle-upsert texts (F5 set). The first pattern returned nothing, so I reran it in call 2.
2. Grep for raddle upserts, non-test `PromoteTo(` callers and Sketch-promote wording in .md files (F5, F7, F2, F4 sets): the call sites and docs outside the files I already had open.
3. Read the `Rerender` callers in cli.go and configcli.go and grep `rerender` docs (F1 set): those callers' bodies weren't in my context.
4. Grep plugins, contracts and internal for promote/`depends_on` examples and land-hold wording (F2 and F4 sets): the skill and stencil docs weren't in my context.
