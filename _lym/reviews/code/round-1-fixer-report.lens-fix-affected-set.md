```yaml
lens: fix-affected-set
outcome: reported
```

Two members the fix missed.

**F1: the orch resume has the same flaw and was not fixed.**
- `internal/orchcli/start.go:857` (`resumeOrch`) sets `spec.ResumeSessionID = sessionID` with no `ResumeRunDir`.
- Its `StartSession` result and persisted state hold no run directory.
- Under `auto`, this resume has the same defect F1 describes: the transcript carry and `Prepare` each pick anew, so the resume can land on an account that lacks the transcript.
- The review named only the PR-Review and sampler resumes, so this one was not reported.
- Severity: MEDIUM. The orch resume is a third site under the same premise, and F1 was BLOCKING. This site may be outside the fix's mandate, but it is a member of the set the finding describes.
- Evidence: the grep of `ResumeSessionID` setters in non-test code shows the setters in `accountrelaunch.go`, `relaunch.go` and `crashresume.go`, which carry the run directory, and the two fixed sites. `orchcli/start.go:857` is the only other one.

**F4: one stale "new auto worktree" line remains.**
- `docs/reference/claude-accounts.md:205` still reads "Its last line names the account a new `auto` worktree would take now, and why."
- The fix edited line 199 of the same file but not this one.
- Severity: LOW. This is a missed twin in the file the fix touched.

I did not re-check `battencli/cli.go:303` ("before a new worktree takes the slug"). It describes the drop of an old row at creation, not the pick, so it is not part of the F4 set.

I checked no other findings.

Tool calls:
1. `grep` of `ResumeSessionID` setters in non-test `internal` code. My context lacked a whole-tree search.
2. `grep` of stale "new worktree takes/gets" wording. The first attempt broke on backticks in the shell, so I reran it in call 3.
3. `sed -n 835,875p internal/orchcli/start.go` plus the corrected wording `grep`. I needed to see whether `resumeOrch` passes a run directory, and I had never read that file.

I created no throwaway repositories.
