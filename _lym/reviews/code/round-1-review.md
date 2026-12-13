---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/prompt.go#fixScopeRules
    summary: Green is defined only as a Go-shaped call over the packages the fix changed, so a fix that changed no Go package, or a fixer on a python, dotnet or typescript hub, gets no call it can run as written.
    fix: "In fixScopeRules' FixScopeSource string in internal/burlerengine/prompt.go, replace the sentence \"Green means a `lym gate test --guards` call over the packages the fix changed passes: \" with text that also names the case it misses. For example: \"Green means a `lym gate test --guards` call passes, naming as targets the Go packages the fix changed, or no target when it changed no Go package or the hub's scoper is not `go`, so the call takes the scope its diff computes: \". Keep the rest of that sentence and the scoper fallback sentence as they are. Change the matching line of the fixScopeRules doc comment and of the FixScopeSource bullet in internal/burlerengine/doc.go (\"Green is a gate call over the changed packages ...\") to the same rule. Facts read: internal/gatecli/doc.go:413-414 says the guard step runs after any computed scope under the go scoper, and the python, typescript and dotnet sections of that doc derive a scope for a call with no targets. Unverified: how each non-go scoper's tier commands take explicit targets that name a source directory."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/prompt_test.go#TestComposePrompt_FixScope
    summary: "The two added requireContains assertions check static prompt prose by substring and would still pass with either rule inverted, yet the added comment line says they prove both rules."
    fix: "In TestComposePrompt_FixScope's source subtest in internal/burlerengine/prompt_test.go, delete the two added lines requireContains(t, got, \"`git commit -m <message> -- <paths>`\") and requireContains(t, got, \"`lym gate test --guards`\"). Also delete the added doc-comment line \"Its commit rule names each commit's own paths, and its green gate runs the repository's guard tests.\" The test's remaining assertions keep the scope switch it pins. Unverified: that the remaining test still fails once the code it covers is broken. This drop needs no red-check, since it adds no assertion."
---

The diff carries out both goal points of the amended board entry.
Issue #448: each commit is now a pathspec commit naming its own paths.
Issue #447: green is now a `lym gate test --guards` call.
I tested the commit rule in a throwaway repository, and it holds for every shape the focus names:

- a removal staged by `git rm` stays out of another finding's commit, and is recorded later by its own pathspec commit;
- a plain `rm` is recorded by a pathspec commit;
- a rename is recorded through `git mv`, or through a plain `mv` with `git add -- <new>`, when the commit names both paths;
- a new file that was never added fails with "pathspec … did not match", which the rule's `git add -- <path>` step covers;
- a path staged and then edited again is committed at its working-tree content.

A pathspec commit fails during a merge ("cannot do a partial commit during a merge").
No source-scope burler fixer reaches that state, since Parent-Align's merge fixer is `landingshed`'s.

I read the code behind the guard claim.
With no `--gate`, `withOnlyTests` holds nothing back (`internal/gatecli/only.go:35`).
For explicit targets, `scanGuards` counts every guard test as left out (`internal/gatecli/guardscan.go:33-53`).
So `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` runs in `cmd/lym/filelength_test.go:104-106`, although it carries `//lym:only darn-guards parent-align finalize`.
The change description's claims match the diff.
The `two-way` door and the `burler` blast radius fit a prompt-only change.

### [MEDIUM] Green names no call for a non-Go change or a non-go scoper

**Location:** `internal/burlerengine/prompt.go#fixScopeRules`

**Issue:** The darn and hardener recipes run `fix-scope: source` on any hub (`contracts/recipes/darn-recipe.yaml:245`, `contracts/recipes/hardener-recipe.yaml:113`).
The new green rule says to call over "the packages the fix changed".
A fix that touches only a stencil, Markdown or config file changed no package.
Under the python, dotnet or typescript scopers, explicit targets are not Go packages.
The fallback sentence covers the `--guards` refusal, but it does not say which targets to name in either case.

### [LOW] Prose assertions in TestComposePrompt_FixScope

**Location:** `internal/burlerengine/prompt_test.go#TestComposePrompt_FixScope`

**Issue:** The rubric's test-economy bullet counts a new assertion on static prompt prose as a finding.
The two new substring checks fail only when a phrase is removed.
An inverted rule, such as "never run `git commit -m <message> -- <paths>`", still passes them.
The added comment line claims more than they check.

## Rejected

- A merge-in-progress pathspec commit fails: rejected, since no source-scope burler fixer commits mid-merge; Parent-Align's merge fixer is `internal/landingshed/fixer.go`'s.
- Other fixer stencils, such as `landing-template-fixer.md` and `loom-fragment-arbiter-fix.md`, keep their commit forms: rejected as a scope finding, since the board entry names only the burler code fixer.
- The prompt does not tell the fixer how to handle a `done: false` answer: rejected, since the session's standing gate rule already covers that answer, and the diff did not change it.
