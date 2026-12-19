```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 and F2 proposals the fixer applied as proposed.

1. **LOW**: `darn-fragment-bug-entry.md` lines 8-10. F1's proposal scoped only the opening sentence, so the instruction right after it is still unconditional.
   - **Case:** a writer fixing a typo in a `.md` stencil on a `bug` entry reads "a fix that changes code needs a test", then immediately "Write a test that reaches the bug through code the merge base already has, so it fails on the merge base and passes with the fix."
   - **Contradiction:** nine lines later it reads "needs no test". This is the contradiction F1 set out to remove.
2. **LOW**: `darn-recipe.yaml`, the comment above `- name: red-first`. F2's proposal adds the pass but leaves the later unqualified sentence "A diff that adds no test holds the run without spending an attempt until a new commit or that record lands."
   - **Still wrong:** a prose-only diff adds no test and does not hold. The review's own Issue line named this unstated exception, and the fragment got an "Otherwise" for it while the comment did not.
   - **Antecedent:** the inserted line ends "passes with no record". That now sits between "that record" and the `No test seam` / `No bug fixed` records it refers to.

I made no further tool calls and created no throwaway repositories.
