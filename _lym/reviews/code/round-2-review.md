---
verdict: APPROVED
findings:
  - id: F1
    carries: F11
    severity: LOW
    class: design
    location: internal/shellguard/amend.go#amendCommandPattern
    summary: "The amend deny still lets a global flag's value word through when it is quoted or set apart from its flag: git -C \"/x\" commit --amend, git -C \"/home/u/my dir\" commit --amend, git -c \"user.name=a b\" commit --amend, git --git-dir /x/.git commit --amend and git --work-tree /x commit --amend all pass, since the -C and -c value is scope.word(), which holds no quote or backslash"
    fix: "In amendCommandPattern (internal/shellguard/amend.go), match the value of -C and -c with scope.argument() in place of scope.word(), which already takes the quoted forms of the scope as the commit arguments do: `-C[[:space:]=]+` + scope.argument() + `|-c[[:space:]]+` + scope.argument(), and add an alternative `--(git-dir|work-tree|namespace)[[:space:]]+` + scope.argument() beside them, keeping the `-` + word alternative for every other flag word. Say in the doc comment that a -C or -c value and the separate value of --git-dir, --work-tree and --namespace may be quoted. Add deny rows to TestRows_PatternsDenyAndAllow in internal/shellguard/rows_integration_test.go: {\"amend\", \"commit_amend_after_a_quoted_dash_c\", `git -C \"/x\" commit --amend`, true}, {\"amend\", \"commit_amend_after_a_quoted_config\", `git -c \"user.name=a b\" commit --amend`, true} and {\"amend\", \"commit_amend_after_a_git_dir_word\", \"git --git-dir /x/.git commit --amend\", true}, then regenerate the claudeengine settings golden. Unverified: that scope.argument() renders a working value pattern inside the bash -c single- and double-quoted scopes for these flags; run the new rows and the existing amend rows once to confirm no allow row turns into a deny."
prior:
  - id: F1
    status: resolved
    answer: The verb now calls pusherVerbDeps, and the TheVerbsGuardRunsOnAPausedPair row fails when that helper builds the commit's check, since the paused pair's skip then logs nothing; this is the named-function fallback F1's fix offered.
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
    answer: The check stop is now cleared in attemptPush once the pause read and the guard pass, and AHoldingPauseKeepsAnEarlierCheckStop pins that a holding pause keeps it; the fixer's reason for clearing there and not in recordAttempt holds.
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
    answer: workRemains returns the reason only for an ahead or gone worktree, and a failed re-take of the lock now leaves through leaveToLockHolder; the fixer's reason for not declining a level worktree holds.
  - id: F10
    status: resolved
  - id: F11
    status: open
  - id: F12
    status: resolved
  - id: F13
    status: resolved
---

### [LOW] The amend deny lets a quoted or separate global-flag value through

**Location:** `internal/shellguard/amend.go#amendCommandPattern`

**Issue:** F11's fix made `-c` take its value word, and `git -c user.name=x commit --amend` is now denied.
The value is matched by `scope.word()`, whose class excludes `"` and `\`, so a double-quoted value, the form a directory with a space or a config value with a space takes, ends the flag loop before `commit`.
The rendered hook from `internal/shuttleengine/claudeengine/testdata/settings-golden.json`, run with `grep -E` over Bash payloads, passed `git -C "/x" commit --amend`, `git -C "/home/u/my dir" commit --amend --no-edit`, `git -c "user.name=a b" commit --amend`, `git --git-dir /x/.git commit --amend` and `git --work-tree /x commit --amend`.
It denied the unquoted and single-quoted forms and every row the test table lists.
A quoted `-C` path is an ordinary spelling for an agent working through `git -C`, and the doc comment says a -C flag takes its directory word without naming the quoted form as a pass.

## Focus verdicts

- `pusher.go` and its tests: a test fails if `pusherVerbDeps` stops building `newPusherPrePushCheck`.
  The verb's `RunE` calling `pusherDeps` with another check directly would pass every test, but the named helper makes that a visible edit; no defect.
- `settleLevelEntry`: `ALevelPassKeepsAHeldEntryAsNotOwed` seeds `Declined`, `CheckStop` and `LastFailure` and fails if a level pass keeps any of them; an entry with nothing held is removed whole.
- `Declined`, `CheckStop` and `LastFailure`: every write goes through `pushledger.Update`, and `recordDeclined`, `recordFailure` and `markOwed` test their condition again inside it.
  A non-check reason never replaces a check stop, and a failure keeps it.
  The check stop clears only once an attempt passes the guard, or on a level pass.
  `owedLine` reads a `Declined` as not retried and a `LastFailure` as retried, which matches what restarts the pusher.
- `Run` exits and `guard`: every declining exit logs and records its reason, and the notice says `already paused` when the pause seam paused nothing.
- `amend.go`: see the finding above.
- Change description, resume help and `tenderengine/doc.go`: the Merge danger lines read `one-way` and `hub`, the recorded-reason claims match `recordDeclined`, `declineStart` and `recordAttempt`, and the lift text matches `spawnOwed`.

## Below the incremental bar

These are below `BLOCKING` and are not raised as findings in this incremental round.

- `Run` returns a failed lock take, and a read failure in `workRemains`, without `noteDeclined`, so a detached pusher ends on them with no log line and no `LastFailure`, though `Run`'s doc says it writes the failure that ended it.
- `noteDeclined` runs after `release()`, so a pusher that a new commit started can have its fresh entry overwritten by the old pusher's reason until its next pass.
- `pushUntilLevel` declines on a failing condition before it reads `Ahead`, so a level worktree with a hand-over mark prints a `declined` field, unlike the same case after a level pass.
- A summary whose only not-retried line is `no pusher has tried it yet` ends by saying each other branch needs the step its reason names, though that reason names none.
- A lift of a hub pause skips a pair a run pause still covers, though such a pair's pusher may now push; the next commit or dobby tick starts it.
