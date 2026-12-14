```yaml
lens: fix-code-consistency
outcome: reported
```

Task: the consistency check of the fixer's change set (fix-code-consistency lens).

**Sets left unchecked**
- F1: searched only the test files of the shim-related packages, not the whole repository.
- F4, F6, F7, F9, F10: judged from the context, with no new search. I saw no missed member for F4, F6, F7 or F10, or among F9's four pathspec variables.
- F2: the PATH search covered docs, contracts and Go sources. The `Argv` callers came from the fixer's earlier grep, and I saw no session start among them that lost the prefix.

**Findings**

1. `LOW`: `contracts/orchrole/role-beams.md:136-139` (F5 sibling).
   - The fix added the one-repository-hub refusal note to the `fetch --prune` at line 202, but not to the earlier `git -C <records repo> fetch origin` in the beam-ready check.
   - Line 139 says "The same read serves a one-repository hub". There the records repository is the code store, so a tented orch's fetch is refused.

2. `LOW`: `internal/gitshim/run.go`, `readCommitAhead` and `requestFor` (F3, "a refused commit -a leaves its stage behind").
   - An empty message is a member the preflight misses. `commit -a -m ""`, or `-F` on an empty file, reads without error, so the stage is sent. `requestFor` then answers "Aborting commit due to empty commit message."
   - Real git aborts that call with the index unchanged.
   - `internal/gitshim/doc.go` names only a hook failure as leaving the stage. A message that is empty before the hooks could be refused in `readCommitAhead`.

3. `LOW`: `internal/gitshim/read.go`, `readBranchSwitch` (F8, forms that create a branch but pass).
   - `git switch <name>` and `git checkout <name>`, where only `origin/<name>` exists, still pass. Git's default guess creates a local tracking branch in the code store.
   - The changed doc comment says it "refuses a checkout or switch that creates a branch, a tracking one included", which the code does not hold for this form.
   - Refusing it needs a ref lookup, so narrowing the comment is the smaller fix.

4. `LOW`: `internal/shuttleengine/tenter_test.go`, `TestTentAccount`.
   - A revival now never reads the starting process's `PATH`.
   - The row `ARevivalStartedWithAShimDirectoryOnPathStacksNone` and the `shimOnPath` comment ("for a revival or code run") still describe the old mechanism. The row's shim setup now has no effect.

Outside the named set: several Go way-forward messages also name `git branch -D`, `fetch` or `push` (for example in `adoptcli`, `prreview` and `battencli`). I did not check whether a tented agent can receive them, and the fix did not touch them.

**Tool calls**
- Grep of `contracts`, `internal` and plugin paths for refused git forms: the fixer's search covered only `contracts` with a narrower pattern.
- Grep of the backticked git commands in `contracts/orchrole` and of hand-written shim or merge state in tests: the context did not list them.
- Grep of docs and sources for shim `PATH` wording: the context had no docs search.
- Read of `role-beams.md` lines 130-141: the context started at line 150.

I created no throwaway repositories.
