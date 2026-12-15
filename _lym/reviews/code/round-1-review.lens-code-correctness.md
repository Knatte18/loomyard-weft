```yaml
lens: code-correctness
outcome: reported
```

The diff changes no code path, only the fixture constants and the restore comment. I found no correctness findings.

| Function or branch | Case run | Result |
|---|---|---|
| `realNumber = 6`, `realBranch = "fixture/prreview"` (`review_realgithub_test.go:36-37`) | Checked against GitHub's live state: PR #6 is OPEN, its head is `fixture/prreview`, its base is `main`, and its head SHA is `536f1b90…`. The branch tip and `refs/pull/6/head` both hold that SHA. | Correct |
| `realOrigin`, from the unchanged `realOwner` and `realRepo` (`:41`) | Gives `https://github.com/Knatte18/lym-test.git`, the repository PR #6 is on. | Correct |
| `ls-remote origin refs/heads/fixture/prreview` (`:70`) | With the slash branch present, `remoteTip` is `536f1b90…`. With the branch missing, the output is empty and the Fatalf says to restore PR #6 and its branch. | Correct, and the error is reported, not swallowed |
| `Review(Number: 6)`, then `fabricengine` Add with `OriginBranch: "fixture/prreview"` (`review.go:123`, `add.go:301-303`) | `codeBranch` is the origin branch name verbatim. `RecordsBranchName` derives from it, and a slash is a valid ref path. The pair slug is `Slug(6)`, so the slash never reaches slug validation. | Correct |
| Assertions on `result.Branch`, `@{upstream} == "origin/fixture/prreview"` and the record's `Pair{6, "fixture/prreview", …/pull/6}` (`:86-101`) | Each one compares against the same constants Review is handed. Nothing depends on PR #2's title, files, commit count or SHA. | Correct |
| Restore comment: `git fetch &lt;url&gt; refs/pull/6/head`, then `git push &lt;url&gt; FETCH_HEAD:refs/heads/fixture/prreview` (`:28-29`) | The fetch with no destination writes FETCH_HEAD, and push resolves FETCH_HEAD as its source. The push recreates the branch at the PR's kept head, so it must run before `gh pr reopen`, which is the order the comment gives. | Correct |
| Fallback: "open a new one … set realNumber" (`:32`) | The new PR's number replaces 6 in the code only. The comment's literal 6 is outside this lens; it belongs to affected-set. | Correct in code |

Findings: none.

Tool calls:
1. grep for `OriginBranch` in `internal/fabricengine`: the manifest lacked the hop from `Review` into Add.
2. Read `internal/fabricengine/add.go` lines 180-359: to check how a slash-named origin branch becomes the pair's branch.

I created no throwaway repositories.
