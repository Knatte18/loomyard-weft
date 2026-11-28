```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning each finding's set search to see whether the F1–F3 fixes cover every member.

Unchecked findings: none.

**LOW: `docs/overview.md:1421` (F3 fix), sibling lists of the same set still omit jacquard.**
The fixed line now counts jacquard among the runs whose fixer escalate halts with `EscalateStopPrefix`. These statements of the same set still read "tapestry, darn or sampler" (or "tapestry and darn"):
- Specs and orch role text:
  - `contracts/specs/loom-status-spec.md:134`, `:137` and `:145`
  - `contracts/specs/landing-fixer-report-spec.md:31`
  - `contracts/orchrole/role-landing-halts.md:33`
- Go comments:
  - `internal/landingshed/handback.go:3` and `:22`
  - `internal/landingshed/parentalign.go:127`
  - `internal/landingshed/doc.go:78`
  - `internal/landingshed/fixerrun.go:383`
  - `internal/battenshed/deps.go:283`
  - `internal/battenshed/innerrun_binaryrestep.go:56`
  - `internal/battencli/wire.go:1344` and `:1848`

Evidence: `EscalateJudgedFirst: recipeIsLoom(recipe)` (`internal/loomcli/landingdeps.go:130`), and `contracts/recipes/jacquard-recipe.yaml:98` declares `contract: loom` and has Parent-Align and Finalize rows. `role-landing-halts.md:33` matters most, since the orch acts on it. These sites were already stale before this fix, and the review named only the overview line.

**LOW: `contracts/orchrole/orch-role.md:46` (F2 fix), a sibling inner-run list still omits jacquard.**
`contracts/orchrole/role-beams.md:77` says "a task run's is a tapestry, motif, darn or sampler row, a beam's is Beam-Up or a later pawl row". The orch uses it to tell a task run from a beam, and a jacquard run is a task run (`childRecipeSupported`, `internal/battencli/wire.go:611`). The line also omits raddle and hardener.

**F1:** no other site says raddle may choose tapestry for a part.

Outside my lens: `plugins/ly/skills/board/SKILL.md:66` lists recipe names as "`tapestry`, `darn` or `motif`". It is not about raddle's choice or inner runs, so I do not count it.

Tool calls (4 of 6):
1. Searched for raddle-part recipe mentions (F1). My context lacked a search keyed on raddle's choice; the regex was too complex and returned nothing.
2. Searched inner-run recipe lists lacking jacquard and read `childRecipeSupported` (F2). My context held only the lists that name tapestry next to another recipe.
3. Searched escalate-halt recipe lists and read `handback.go` (F3). My context had not shown the full set or the halt predicates.
4. Reran the F1 search with a simpler pattern and read `role-beams.md:72-80`. Call 1 had failed, and my context showed only line 77.
