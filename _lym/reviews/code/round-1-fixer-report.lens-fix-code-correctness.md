```yaml
lens: fix-code-correctness
outcome: reported
```

No findings. I read the fix through the correctness lens and found no wrong result and no caller left broken.

I traced one input per changed branch:

- **`checkProjectRules`, kind change:** `UpsertTask({"slug":"p1","kind":"task"})` on `newMembershipBoard`. The loaded entry is a project, the entry the write leaves has kind task, so the skip condition is false. `checkRemovedProject("p1", after)` then finds `m`, `p2` and `paired` still naming `p1` and refuses. `p2` is a project member of `p1`, so refusing it is correct.
- **`checkProjectRules`, other branches:**
  - A project that stays a project is skipped.
  - A removed project goes to the refusal.
  - A non-project in `loaded` is skipped.
  - A rename of `p1` is skipped. Per `checkProjectRules`' doc, `loaded` holds entries under the slug the write renamed.
  - A kind change with every member done passes, because `checkRemovedProject` counts only members not done.
- **`checkProjectRules`, caller:** the only non-test caller is `board.go:182`, and its signature is unchanged.
- **`ListMembersBrief`, the three cases:**
  - Board directory absent: the empty store is used and `root` answers `[]`.
  - Stat fails other than not-exist: `loadStore`'s error is returned.
  - A named project: `isMember` is an exact match on `brief.Project`, and a slug that is not a project entry is refused.
- **`ListMembersBrief`, root:** the filter keeps `!projectSlugs[brief.Project]`, which covers an empty project and a removed one. A project entry is itself listed under `root`, as the CLI step expects (`outside`, `proj`).
- **Compile:** the `after` shadow I would have flagged was already renamed to `kept`/`stays` before the commit, and the gate passed.
- **Tests fail with the defect in place:** the fixer's red-check broke both fixes. `KindChangeAwayFromProjectWaitsForEveryMemberToBeDone` failed with `error = nil`, and `RemovalWaitsForEveryMemberToBeDone` failed on `m`, `p2` and `paired` missing from the `root` listing. The restore left `git diff` empty.
- **Unchecked: other kind-changing writers.** My grep for another writer changing a project's kind away from project turned up no such non-test code. The match shown is a constant-declaration false positive, so I treat none as found. I did not read `promote`, the family conversion or the replay.
- **Unchecked: F2 error branch.** Nothing exercises the non-not-exist stat error path. That path rests on `loadStore`, and the rubric does not require a test for it.

Tool calls (1 of 6):
1. `grep` for kind assignments in non-test code and for `checkProjectRules` callers: my context did not show other writers of `Kind` or other callers of the changed function.

No throwaway repositories created.
