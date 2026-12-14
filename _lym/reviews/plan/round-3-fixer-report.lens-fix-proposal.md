```yaml
lens: fix-proposal
outcome: reported
```

Restating: fix-proposal lens, challenging the reviewer's proposals for F16, F17 and F18 as carried out.

**Findings**

1. **BLOCKING.** `07-gitshim-reading.md`, `reset` bullet ("with `--mixed` or no mode and no `--`, a sole positional that `IsCommit` does not name" is a path); `08-gitshim-run.md`, `IsCommit` as `rev-parse --verify --quiet &lt;rev&gt;^{commit}`.
   - `git reset :/&lt;msg&gt;` still passes the shim and moves the branch.
   - `:/first^{commit}` is read as a regex that includes `^{commit}`, so `IsCommit` answers false and the call is taken as the path form. Real `git reset :/first` takes it as a commit.
   - Reproduced on the host git: `rev-parse --verify --quiet ':/first^{commit}'` gave rc=1, then `git reset ':/first'` gave rc=0 and HEAD moved from `third` to `first`.
   - This is F18's premise (the commit-or-path choice passes a ref-moving reset) left unresolved for another input.
   - The D4 refusal of "a pathspec opening `:`" does not clearly reach it, since the card says the path form passes.
   - A possible change: a sole positional opening `:/` is the commit form (or is refused), with a `TestRead` row. Alternatively, `IsCommit` resolves the rev first and checks the object's type in a second step.

2. **LOW.** `04-fabricengine-host-git-request.md`, **Uses:** (F17's proposal removed `internal/fabricengine#Open`).
   - The card's **Test.** still requires `Fabric.MergeContinue` after a conflicted merge, and broad tests get a `*Fabric` from `fabricengine.Open(pair)` (for example `internal/fabricengine/broadmerge_test.go:164`, `broadguards_test.go:309`).
   - `Open` is therefore still used by the card and should stay in **Uses:**. Only the "Open the pair" wording in **The facts.** had to go.

I found nothing wrong with F16's proposal: `hostgit.go:29` is the only literal, and every `moveOwnRef` caller passes `hostRunReason`.

`git reset --hard HEAD~1 --` does move the branch on the host git, which confirms the fact F18 left unverified.

Throwaway repository created and removed: `.scratch/gitcheck-fix-proposal`.

Tool calls:
- Bash (scratch repository): how git reads `:/msg` and range revisions in `reset`; my context had no run of it.
- Bash (grep of `broad*_test.go`): how the tests obtain a `*Fabric`; those files were not in my context.
- Bash (scratch repository, then `rm -r`): whether `reset --hard HEAD~1 --` moves the branch; the review marked it unverified.
