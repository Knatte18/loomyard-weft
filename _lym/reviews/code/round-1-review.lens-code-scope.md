```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the goal points of the decision record, which has no plan and no `Added after Discussion` entries.

**Decisions (goal points of the board entry under `## Goal`)**
- G1, from issue #448: a per-finding commit must not sweep in files left staged. The fix is a `git diff --cached --stat` check or a pathspec commit (`git commit -- <paths>`).
- G2, from issue #447: the fixer's gate step must also reach the repository-wide guards (here `cmd/lym`). This can be done in the fixer's instructions or by having `lym gate test` add them.
- `Added after Discussion` entries: none.

**Per change**
- C1, `internal/burlerengine/prompt.go` `fixScopeRules`, the pathspec-commit paragraph (`Each commit takes only the paths…`, `git add -- <path>`, `git commit -m <message> -- <paths>`, and the ban on bare `git commit` / `-a` / `git add -A`): traces to G1. It is the pathspec option the goal names.
- C2, `prompt.go` `fixScopeRules`, the green definition (`lym gate test --guards` over the changed packages, and the fallback when the scoper refuses `--guards`): traces to G2. It is the instruction-side option the goal allows. It reaches the guards through `--guards` instead of naming `cmd/lym`. Since `--guards` scans every `//lym:guard` test in the module, `cmd/lym`'s file-length guard is covered (`cmd/lym/filelength_test.go:104`). A call without `--gate` holds nothing back (`internal/gatecli/only.go:34-36`).
- C3, `prompt.go`, two new lines in the doc comment of `fixScopeRules`: forced by C1 and C2, since the function's contract changed.
- C4, `internal/burlerengine/doc.go`, two lines in the FixScopeSource bullet: forced by C1 and C2, since the package doc states the fix-scope contract.
- C5, `internal/burlerengine/prompt_test.go` `TestComposePrompt_FixScope`, two `requireContains` assertions and one comment line: forced by C1 and C2, as the test of the changed output. Test economy belongs to another lens, so I make no scope finding here.

**Per decision**
- G1: built by C1, with C3, C4 and C5.
- G2: built by C2, with C3, C4 and C5.

**Findings**

None. Every change traces to G1 or G2 or is forced by one, and both goal points are built. The diff changes only the source fix scope, which is the code fixer's path. It leaves alone the overlay scope and the other fixer stencils (`landing-template-fixer.md`, `loom-fragment-arbiter-fix.md`), which the goal does not name. So nothing in the diff is unrequested, and the goal's own fixer is not left unchanged.

Tool calls: none.
