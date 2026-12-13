---
round: 1
focus:
  - "internal/gitexec/freeze.go and gitexec.go, read against tenter's freeze verb at the commit go.mod pins: the 10 s hold applies to whatever git child is wrapped, remote calls (fetch, push, ls-remote) with their own deadlines and stall handling included. Settle what a git child that runs longer than the hold does, and what the caller is told."
  - "gitexec.go runAttempt with proc.ConfigureGroupKill: on the remote path the direct child is now `lym tenter freeze`, not git. Settle whether deadline and stall kills, WaitDelay, stdin, extra env, the GIT_TRACE_PACKET file and exit codes still reach git and come back as before, and whether a killed verb leaves a start frozen or git running."
  - "A git child under the freeze can itself start lym or git, through lym's hooks or a `lym` process that runs gitexec. Settle what such a nested freeze does while the outer hold stands, and whether starting `lym tenter freeze` itself runs any git first."
  - "The exit-125 reading in runAttempt: settle every way a wrapped call can end 125, or fail inside the verb or lym's dispatch with another status (no match, unsettled path, git lock held, cgroup failure, unreadable registration dir), and how each surfaces against the refusal the doc describes. Include what the verb prints to stderr or stdout when git does run."
  - "Callers of gitexec that branch on *GitError, on an exit code or on a nil error (retry loops, the pusher, the gate's fingerprint, probes that treat any failure as 'no'): settle what each does with *FreezeRefusedError."
  - "Scope against the Aim, 'every host git child in a worktree with a tented start': enumerate the ways lym starts git or reads a repository through an external program (inside gitexec, the config listing, version probe and remote-URL exceptions included, and outside it, raw pinned sites and dependencies), and settle which run unfrozen and whether each exception holds its stated reason."
  - "freeze.go startRegistered, registrationDir and the Linux/tent/test-binary conditions: settle whether they agree with how tenter at the pinned commit registers starts, resolves the directory and matches the call's directory (including a --git-dir or -C the call names, and an environment such as a daemon's or hook's that lacks XDG_RUNTIME_DIR)."
  - "internal/gitexec/freeze_linux_test.go and testmain_test.go: settle whether each case would fail if the behaviour it names were removed (notably the other-tree and inside-a-tent cases), whether any case can reach the machine's real starts, and whether a successful hold of a live start is covered anywhere."
  - "The prose of the change (gitexec/doc.go Tented starts, PATTERN.md line, pattern/PATTERN-gitrepo-client-boundary.md and its (test) tag, grants.yaml comments): settle whether each claim matches the code and the pinned tenter, and whether the agent policy still matches tenter's lym-agent copy at that commit."
---

The decision record's Scope, Decisions, Constraints and Acceptance criteria sections are empty, and there is no plan.
The answer key is therefore the Aim, the tenter freeze contract and the two operator conditions of 2026-12-11.
The weight of the change is in `internal/gitexec`: wrapping every git child changes its timing, process tree and failure modes.
