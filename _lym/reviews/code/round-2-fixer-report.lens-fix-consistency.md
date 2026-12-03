Lens fix-consistency, scope: do the F1 edits agree with their twins and the summary?

no findings

- The commit-step text ("Commit on the task branch after each coherent step") exists only in the two darn fragments, and both were edited with identical wording.
- `fixScopeRules` in `internal/burlerengine/prompt.go` is the commit rule for the Code-Burler-Fix fixer. The overlay branch has no commit step, so the new sentence correctly sits only in `FixScopeSource`.
- Nothing under `docs`, `internal`, `contracts` or `pattern` still says "no writer stencil" other than the summary line the fixer rewrote.
- The webster body already names `lym loom lint-comments`, so it is not a twin that was missed.

Tool calls:
1. grep over `contracts` and `internal` for the commit-step phrases, to find twin stencils. My context held only the two fragments.
2. grep over `docs`, `internal`, `contracts` and `pattern` for "No writer stencil", to find stale copies of the removed claim. My context held only `summary.md`.

I created no throwaway repositories.
