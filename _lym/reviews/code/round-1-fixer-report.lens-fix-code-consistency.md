```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fixer's change set against its surroundings and covered sets.

Sets left unchecked: none. F1 (role-end lists), F2 (docs on the re-step cap and `resume_stop`), F3 (`deliberate_stop` mentions) and F6 (resume claims) were searched; F4 and F7 are single sites.

Findings:

1. **LOW** — the F6 fix qualified `orchcli`'s comments and the summary, but left the same claim as it was in `internal/runproc`.
   - **Changed text:** `internal/orchcli/stop.go:42`, `internal/orchcli/cli.go:138` and the first Design decisions bullet of `_lym/landing/summary.md`. The bullet now says batten cancel's beam stop reaches `SuspendRole` through `BeamDown`.
   - **Evidence:** three comments, all added by this task's diff, still say a cancel never gets resume marks:
     - `internal/runproc/end.go:86`: "It serves the stop of a dobby that is no cancel and no hand-over: the runs it drove go on under the next dobby".
     - `internal/runproc/doc.go:64`: "The stop of a dobby that is no cancel and no hand-over uses it."
     - `internal/runproc/notice.go:36`: `Resumes` "is false for every other end, such as a cancel, a teardown or a hand-over to another machine."
   - **Why it matters:** batten cancel's `StopBeam` and the pawl Beam-Down step both call `BeamDown`, so their dobby end writes `resumes` notices.

No other findings.

Tool calls (all read-only, no throwaway repository created):
- `grep` for `EndRole|SuspendRole`: my context lacked the repo-wide list of role-end mentions (F1, F6).
- `grep` for `resume_stop`, re-step cap and next-driver wording: my context lacked the other docs and comments carrying these claims (F2, F6).
- `grep` for `deliberate_stop` and re-step counting: my context lacked the other sites (F2, F3).
- `sed` spans of `runproc/doc.go`, `runproc/notice.go`, `shedverbs/loop.go`, `PATTERN-shed-driver.md` and its `PATTERN.md` line: my context lacked these passages.
