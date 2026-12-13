```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens on commit 1019356d3, which changes only the prompt text in `fixScopeRules`, its package doc and one test.

**Cases run**

1. **`fixScopeRules`, `FixScopeSource` branch, the commit rule (run in the throwaway repo).** Correct for every shape I ran:
   - **`git rm` for one finding, new file plus edit for the next:** the second commit took only its own paths, and the `D a.txt` entry stayed staged.
   - **Committing that removed path later by pathspec:** recorded the deletion.
   - **Plain `rm`, then a pathspec commit:** recorded the deletion.
   - **`git mv`, then committing old and new paths:** recorded the rename.
   - **Plain `mv` plus `git add -- <new>`, then committing old and new paths:** recorded the rename.
   - **Plain `mv` without adding the new path:** the commit failed with "pathspec … did not match". The rule's "stage a new file with `git add -- <path>`" covers this.
   - **A new file that was never added:** failed the same way, and the same instruction covers it.
   - **Other staged entries (a modified file and another `git rm`):** stayed out of the commit.
   - **A path staged, then edited again:** the commit took the working-tree copy.
2. **Same branch, a pathspec commit while a merge is in progress:** git fails with "fatal: cannot do a partial commit during a merge". This state is not reachable for a burler source-scope fixer: Parent-Align's merge fixer is the landingshed one (`internal/landingshed/fixer.go:34`), not burler. No finding.
3. **Same branch, the green call: `lym gate test --guards <pkgs>` under the `go` scoper with no `--gate`.** Correct.
   - `withOnlyTests` holds nothing back without `--gate` (`internal/gatecli/only.go:35`).
   - `scanGuards` treats every guard test as left out for an explicit-targets scope (`internal/gatecli/guardscan.go:33-53`).
   - So `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym/filelength_test.go:104-106` runs, despite its `//lym:only darn-guards parent-align finalize` marker.
4. **Same call under a non-go scoper:** the gate refuses (`internal/gatecli/tiers.go:256-261`), and the new sentence "Under a scoper that refuses `--guards`, run the call without it" resolves it. Correct.
5. **Same green rule when the fix changed no Go package (a stencil, Markdown or config only), or under the python, dotnet or typescript scopers:** "the packages the fix changed" is an empty set in the first case and an undefined Go notion in the second. The rule names no call for either. Finding 1.
6. **`TestComposePrompt_FixScope`, source subtest, the two new `requireContains`:** they would fail if the phrases were removed. They would still pass if the rule were inverted, for example "never run `git commit -m <message> -- <paths>`". So the new comment line "Its commit rule names each commit's own paths, and its green gate runs the repository's guard tests" claims more than the assertions check. Finding 2.
7. **The `doc.go` and `fixScopeRules` doc-comment lines:** they agree with the rendered rule. Correct.

**Findings**

1. MEDIUM, design. Location: `internal/burlerengine/prompt.go`, `fixScopeRules`, the sentence "Green means a `lym gate test --guards` call over the packages the fix changed passes".
   - Summary: green is defined only as a Go-shaped explicit-package call. A fix that changes no Go package, or one on a python, dotnet or typescript hub (the darn and hardener recipes run `fix-scope: source` on any hub), gets no defined call: an empty package set, or "packages" that the scoper's explicit targets do not mean.
   - Fix direction: name the call for that case. A no-target `lym gate test --guards` takes the computed scope, which under the go scoper already plans the guard step (`internal/gatecli/doc.go:413-414`).
   - Evidence: `internal/gatecli/doc.go:276,293,413-414,434`; `contracts/recipes/darn-recipe.yaml:243-245`; `contracts/recipes/hardener-recipe.yaml:111-113`.
2. LOW, design. Location: `internal/burlerengine/prompt_test.go:384,397-398`.
   - Summary: the two added assertions check static prompt prose by substring, and they would still pass with the rule inverted. The test's comment claims they prove the commit rule names each commit's own paths and that the gate runs the guard tests.
   - This is the rubric's "new assertion on the static prose of a stencil, spec, doc or other text".
   - Evidence: `internal/burlerengine/prompt_test.go:397-398`; `internal/burlerengine/template_test.go:22-27`.

Throwaway repository: I created none. The handler's `.scratch/gitcheck-review` supplied the git results above.

Tool calls: none.
