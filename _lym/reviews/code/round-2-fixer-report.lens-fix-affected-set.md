Task: check that the F1 fix covers every writer prompt that tells a writer to commit, not only the three the review named.

Findings:

1. **LOW**: the weaver batch writer stencil was not covered.
   - Changed text: none; the fix left `contracts/stencils/weaver/weaver-template-batch.md` alone.
   - Summary: its commit steps (lines 103-106) and its batch-gate step (line 128) never name `lym loom lint-comments`.
   - Evidence: grep for `lint-comments` in that file returns nothing. The webster implementer stencil already names it, at `webster-body-implementer.md:118`.
   - Unverified: whether the weaver batch gate runs a `comments` lint at all. If it does, those writers meet the same rejection-before-hint problem F1 describes. If it doesn't, there is no finding.

2. **LOW**: the new text in `internal/burlerengine/prompt.go`'s `FixScopeSource` branch reaches every burler row with `FixScope: source`, not only Code-Burler-Fix.
   - Summary: `fixScopeRules` serves any profile with `FixScopeSource`, and `entries_harden.go:64` shows other such rows, for example a Harden fixer.
   - Evidence: `prompt.go:356`.
   - The line says to lint "the comments you changed", so it is harmless where no comments change, but it is not scoped to the row the review named.

Not findings:
- `landing-template-fixer.md:45` (commits on the task branch) and the operatoragent and landing PR stencils are not writer prompts of gated rows, so I left them out.
- Both darn fragments are the only two consumers of `make_change`. `spec.go`, `darn-template-write.md` and `stencils.go` only wire them in, so the darn side is fully covered.

Tool calls (2 of 6):
1. `grep -rnl` for commit and push phrases across `contracts/stencils` and `internal`, plus `grep -rn make_change`. I needed the full set of stencils that tell a writer to commit, and the consumers of `make_change`.
2. `grep` of the weaver batch and landing fixer stencils for commit and `lint-comments` lines, plus `grep` for `FixScopeSource` users. I needed to see whether those stencils name `lint-comments`, and which rows share the changed branch.

No throwaway repositories created.
