```yaml
lens: fix-proposal
outcome: reported
```

**LOW** — lines 32-33, "Then set realNumber to its number and use that number in the commands above."
- Summary: the instruction can't be followed in the order the comment gives. It sends the reader to a number that does not exist yet, or to a command that no longer applies.
- Evidence:
  - The comment gives three steps in order. The first is `git fetch ... refs/pull/6/head` plus the push that restores `refs/heads/fixture/prreview`. The second is `gh pr reopen 6`. The fallback comes last, and it applies only when that reopen fails.
  - Concrete case: the branch is deleted and PR #6 can't be reopened. The reader restores the branch from `refs/pull/6/head`, which only the old number 6 can supply. They then open a new PR #N from that branch. At that point the fetch and push have already done their work.
  - Using #N in the fetch would read the new PR's head. That head is the same SHA the branch already holds, so the step is redundant.
  - Using #N in `gh pr reopen` would target a PR that is already open.
  - Before #N exists, the instruction cannot be followed at all. The new PR can only be opened from a branch that the 6-based commands restored first.
- A better change: say that the commands above restore the branch from the old pull request, and that after the fallback the reader only sets `realNumber`. The commands keep 6 because they restore history. That makes the finding's premise ("the commands name the old pull request") a description of intended behavior, not a defect.
- Severity is LOW because the comment is not code and breaks no test.

Throwaway repositories created: none.

Tool calls made: none. My context already held the review and the changed file.
