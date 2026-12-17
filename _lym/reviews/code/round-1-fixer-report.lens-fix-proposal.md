```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals (F1, F2, F3) as the fixer carried them out.

Findings:

1. **MEDIUM.** Changed text: the F2 skip in `checkHostGit` (`internal/shuttleengine/tenterreach.go`).
   - Summary: the skip makes three unchanged statements of the refusal too broad. A tented start from a hub worktree root with no git checkout is no longer refused while the policy is missing.
   - Evidence:
     - `pattern/PATTERN-tent-git-writes.md:132` says "A tented launch or revival in a hub is refused while the hub's host git policy is missing or not approved". The bullets under it give the code run as an exception and not this one.
     - `docs/overview.md:859` says "A launch or revival in a hub is also refused while the hub's host git policy … is missing or not approved".
     - `internal/shuttleengine/doc.go:79` says "a launch, revival or restart into tenter in the hub is refused".
   - The F2 proposal asked for the case only in the `checkHostGit` doc comment. Only that comment and the change description carry it.

2. **LOW.** Changed text: the F3 sentences in the `RevivalWrap` and `launchWithTenter` doc comments (`internal/shuttleengine/tenter.go`).
   - Summary: "a host git policy missing or not approved refuses the revival too" (and its launch twin) is unqualified, but F2's skip and the inside-a-tent skip both let such a start through.
   - Evidence: `checkHostGit` returns nil on `seams.insideTent()`, and now on `dotgit.ErrNotRepository`, before it judges any policy.

I built no failing case against the F1 wrapper text. I also found no other case where F2's skip itself is wrong. A broken gitfile also reads as `ErrNotRepository` and is now skipped, but `tentGuards` already tolerates it and such a start was allowed before the reviewed diff.

No further tool calls, and no throwaway repositories.
