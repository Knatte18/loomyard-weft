```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the searches behind the set-shaped findings (F1, F2, F5, F7) and check that the fix covers every member.

Unchecked findings: none of the set-shaped ones. F3, F4 and F6 are single sites, not sets.

1. **LOW (F7).** Changed text: the "earlier tree" sentence added to the four polling stencils.
   - The standing gate rule that agents get from `internal/shellguard/rows.go:726` and `:771` gives the same poll instruction and has no such clause.
   - It reads: "When lym gate test or lym gate card-verify answers done: false, run the same command again in a turn that does nothing else".
   - Every guarded session receives it, including sessions whose own prompt is none of the four stencils (this fix session is one). They can take an earlier tree's exit code as a verdict on their current tree.
   - The review's search covered `contracts/stencils` only.

2. **LOW (F1).** Changed text: `internal/gatecli/cli.go` `Long`, "A run still going is joined even after an edit; --restart starts over instead."
   - F1 asked the help of both verbs to say that a call joins a running run after an edit and starts over once that run has ended.
   - `cardverify.go` `Long` says both, and also says the joined result is for the tree the run started over. `gate test`'s `Long` says neither of the last two since the byte-cap trim. The two sibling help texts now differ.
   - The `--restart` flag text ("without it the call joins that run while it goes on") only implies the ended case. `_lym/landing/summary.md` says the help of both verbs states the new behaviour.

3. **LOW (F2).** Changed text: the new rule at `internal/gatecli/doc.go:515`, that a pass is recorded only while the worktree is still clean.
   - Its sibling at `doc.go:498` still says: "A dirty worktree, judged by `verifytree.DirtyPaths` once per call, neither reads nor writes the record."
   - `stillOnTree` now calls `DirtyPaths` again after each pass. The worktree is judged once at the call's start and again before every record write.

F5 is covered: both full forms now carry `--restart`. The shorter forms in `docs/overview.md:1158` and `:1161` and in the file and function comments are abbreviations.

Tool calls:
- grep for text describing join behaviour: my context held only the sites the fixer had searched with a narrower pattern.
- grep for green-record recording conditions: sites outside `gatecli` were not in my context.
- grep for full verb forms: needed to rerun F5's search after the edits.
- grep for polling instructions in `contracts` and `internal`: `shellguard` and other prompt sources were not in my context.
- grep for "once per call" claims: `starttree.go` and other `doc.go` sections were not in my context.

No throwaway repositories created.
