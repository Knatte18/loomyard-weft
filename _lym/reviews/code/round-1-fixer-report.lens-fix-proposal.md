```yaml
lens: fix-proposal
outcome: reported
```

Task: I challenged the reviewer's proposals for F1–F3, which the fixer carried out.

**Finding**

- **LOW** · `_lym/landing/summary.md`, `## Merge danger`, the blast radius text "batten (a task worktree's bootstrap verb now starts a jacquard child)" (F3's proposed wording).
  - **Summary:** the wording puts the change on the wrong component. The bootstrap verb is unchanged; batten now admits jacquard as a child recipe.
  - **Evidence:** the `childRecipeSupported` doc comment in `internal/battencli/wire.go` says "The admitted recipes are the ones `lym loom start` serves", so the verb already served jacquard. The diff changes only batten's admission list and its refusal text. The same file's `## Changes` section says "`childRecipeSupported` admits jacquard as a child recipe".
  - **Suggested wording:** "batten (admits jacquard as a child recipe, so Run-Shed starts it in the task worktree, and names it in the refusal)".

I found nothing wrong with the other two proposals:

- **F1:** Raddle-File sets `Discussed = true` on filed entries (`internal/boardengine/raddlefile.go:197`), so the jacquard cell with `stored_record` true is the right one. The earlier greps of `internal/raddleparser` showed no check on a cell's recipe, and the raddle stencil lines I read state no conflicting cell mapping.
- **F2:** the new comment text matches `countedRecipes`.

**Extra tool calls (2)**

- `git diff --stat`, plus the diff of `wire.go` and `timingspans.go`: my context lacked the branch's change set, which the F3 blast radius has to cover.
- Raddle stencil line spans and a grep for `jacquard` at the filing and seeding sites: my context held only grep hits from the stencil, so I lacked its surrounding guidance for F1.
