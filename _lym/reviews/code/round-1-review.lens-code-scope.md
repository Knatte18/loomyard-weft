```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's goal points and the record's added entries.

**Decisions**
- G1: red-check order and restore method. The goal has four parts: require the restore and the diff check, with their results read, before a commit sent in a later message; name a restore method that is never pushed; check the other stencils that ask for a hand-made break; consider a mechanical alternative.
- G2: name where a fork's throwaway repository goes, consistently with the edit directive, and let the fork or the fixer remove it.
- G3: decide whether read-only git on `_lym` is allowed, and say so in the rule.
- G4: merge-base figures. Either give a sanctioned way to get one, or tell reviewers not to ask and tell the fixer how to record such a finding.
- G5: keep a parent-made before checkout until the review loop ends, in the implementer and orch stencils. Consider a plan mark for a measurement due after review.
- G6: before a finding narrows when a hook acts on a state, the reviewer reads that state's writer. A proposed test row builds only states a writer produces.
- A1 (Added after Discussion): No test seam. The fix is stencil text, so no test is expected.

**Changes → decisions**
- C1 `burler-step-fix.md` red-check steps 3–4 and the temporary-commit ban → G1.
- C2 `hardener-recipe.yaml` sabotage restore order → G1, the other stencil that asks for a hand-made break.
- C3 `burler-fix-self-check.md`: the `.scratch/` literal path, `rm -r` by the fork, and the fixer removing what is left → G2.
- C4 `burler-cluster-fan.md`: the same fork boilerplate change, plus the handler's removal exception to its write surface → G2. The review forks carry the same rule text, so this follows from C3.
- C5 both engines' `edit-directive.md`: "of a project", and a throwaway repository admitted under `.scratch/` → G2 ("consistently with the edit directive").
- C6 `internal/burlerengine/doc.go`: "scratchpad" becomes "`.scratch`". C3 and C4 force this, because the doc describes where the fork experiments. It is licensed.
- C7 `burler-step-fix.md`: the `_lym` section is rewritten to allow only history-reading git, and the header comment is updated → G3.
- C8 `burler-review-format.md` merge-base bullet, and the deferral paragraph in `burler-step-fix.md` → G4.
- C9 `burler-review-format.md` state-writer bullet → G6.
- C10 `orch-role.md:328-329` and `webster-body-implementer.md:168-170` → G5.
- No test is added → matches A1.

**Decisions → changes**
- G1: C1 and C2. The mechanical alternative was considered and not built; `_lym/landing/summary.md` "Design decisions" says so. The entry only asks for it to be considered.
- G2: C3, C4 and C5, with C6 following from them.
- G3: C7.
- G4: C8.
- G5: C10. The plan mark was considered and declined in the summary, and the entry only asks for it to be considered.
- G6: C9.
- A1: no test added.

**Findings**
None. Every change traces to a goal point or follows from one, and every goal point has a change that builds it.

Outside this lens, for the affected-set lens: `contracts/orchrole/orch-role.md:567` still says never to create a git worktree, clone or checkout under `.scratch`, without the "of a project" qualifier the edit directives now carry.

Tool calls: none. My context already held everything this lens needs.
