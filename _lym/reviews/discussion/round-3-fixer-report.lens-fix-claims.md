```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: I checked every claim the fix added or rewrote against the code at this worktree's HEAD.

No findings.

What I checked:
- **D7 sleep bar.** It says `gateslot.SleepSlack` is 3 times the square root of one more than the before figure. That holds: `internal/gateslot/baseline.go:84-86` returns `3 * math.Sqrt(base+1)`. Calling it the gate's own sampling allowance also holds: `internal/gatecli/ratchet.go:39` uses `gateslot.SleepSlack` as the floor for sleep seconds, and `internal/gatecli/budgetdoc.go:57` states the same thing.
- **D2 Review criterion.** It says the copy path of a two-origin template lives in `internal/hubforge/template.go`. That holds: `CopyHub` (line 426), `CopyRegistered` (441) and `copyTemplate` (449) are there, with the fold's `push --force origin HEAD` at line 479.
- **D7 census.** It says production-verb git starts by an absolute path or with `-c core.hooksPath=…`. That holds: `internal/gitexec/confine.go:125` puts `-c core.hooksPath=&lt;dir&gt;` first, and `internal/gitexec/realgit.go` resolves git to an absolute path. The rule that a bare `git` and its children are left out matches the study's Method (`docs/research/test-git-call-sources.md:48-52`), where a child takes its root process's layer. Calling the result the study's per-test builds through production verbs matches that column's name in the study's table (line 61).
- **D9 and its Review criterion.** These state rules for future parts, not facts about the code. The one fact they rest on, that `git-lookups-in-process` wrote an outcome item, holds: commit `502e78fd4` is on that branch.

Tool calls I made:
1. Listed `internal/hubforge`, its functions in `template.go`, and `hooksPath`/absolute-path handling in `internal/gitexec`. My context lacked the copy path's file and the git layer's argv form.
2. Grepped `internal/hubforge` for `CopyRegistered`, `CopyHub`, `copyTemplate` and the fold push. I needed to confirm the copy path sits in `template.go`.

I created no throwaway repositories.
